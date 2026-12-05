# Sistema Distribuído de Monitoramento Agrícola

Sistema containerizado em **Docker** para monitoramento de cultivo em estufa, desenvolvido para a disciplina de **Sistemas Distribuídos**. A arquitetura integra autenticação assimétrica via **JWT (RS256)** com controle de perfis (`admin` e `cliente`), séries temporais simuladas no **InfluxDB 2**, armazenamento de imagens e metadados no **SeaweedFS**, pipeline de visão computacional (**YOLOv8 + Tesseract OCR**) e proxy reverso **Nginx**.

---

## Arquitetura e Tecnologias Utilizadas

- **Nginx (Porta 80):** Proxy reverso e gateway único da aplicação, servindo o front-end estático e roteando chamadas `/api/*` para os microsserviços internos.
- **Microsserviço de Autenticação (Python 3.11 + FastAPI + MongoDB 7):** Cadastro com perfis (`admin` e `cliente`), login com emissão de **JWT RS256** e revogação de sessão no logout via *blacklist* com TTL.
- **API de Visão Computacional e Consulta (Python 3.11 + FastAPI):** Valida tokens localmente via `JWT_PUBLIC_KEY`, extrai metadados EXIF das fotos, detecta objetos com **YOLOv8n** (`cup`, `vase`, `potted plant`), executa OCR condicional em português (**Tesseract**) e cruza fotos com medições climáticas.
- **InfluxDB 2 OSS:** Banco de séries temporais que armazena leituras simuladas de 10 em 10 minutos (`temperature`, `humidity`, `pressure`, `rssi`) no bucket `horticultura`.
- **SeaweedFS (API S3):** Armazenamento distribuído de objetos para as imagens JPEG originais e seus metadados (`captured-at`, `yolo-objects`, `ocr-text`), com credenciais isoladas de escrita (`admin_writer`) e leitura (`client_reader`).
- **Front-end Web (HTML/JS) & Bruno:** Interface web para login, consulta por período e upload administrativo, acompanhada de coleção de testes no Bruno.

---

## Pré-requisitos

Você **não precisa** instalar Python, MongoDB, InfluxDB ou SeaweedFS diretamente na máquina. Basta ter:

1. **Docker** (com **Docker Desktop** aberto e rodando no Windows/macOS, ou Docker Engine + Compose no Linux).
2. **Git** ou **GitHub Desktop**.

---

## Como Executar o Projeto

### 1. Clone o repositório
```bash
git clone [https://github.com/LaisSMC/fastapi_mongodb.git](https://github.com/LaisSMC/fastapi_mongodb.git)
cd fastapi_mongodb
```

### 2. Configure o arquivo `.env`
O arquivo `.env` não é versionado no Git. Crie uma cópia a partir do modelo `.env.example` na raiz do projeto:

```bash
cp .env.example .env
```

Preencha o `.env` com as chaves compartilhadas no grupo (solicite os valores reais de `JWT_PRIVATE_KEY`, `JWT_PUBLIC_KEY`, tokens do InfluxDB e chaves S3 do SeaweedFS).

### 3. Suba todos os contêineres
Na raiz do projeto, execute:

```bash
docker compose up --build -d
```

Verifique se os **6 contêineres** (`gateway-nginx`, `microsservico-auth`, `microsservico-visao-consulta`, `mongo`, `influxdb` e `seaweedfs`) estão ativos:

```bash
docker ps
```

### 4. Configuração inicial do Token de Leitura do InfluxDB (apenas na primeira execução)
Caso ainda não possua o `INFLUXDB_READ_TOKEN`:
1. Acesse **`http://localhost:8086`** (usuário `admin`, senha `password123`).
2. Vá em **Load Data → API Tokens → Generate API Token → Custom API Token**.
3. Marque apenas a permissão **Read** para o bucket **`horticultura`**, salve e cole o token gerado em `INFLUXDB_READ_TOKEN` no seu `.env`.
4. Atualize os contêineres com `docker compose up -d`.

---

## Endpoints e Acessos Principais

Todas as requisições externas passam pelo **Nginx na porta 80 (`http://localhost`)**:

| Método | Rota | Acesso | Descrição |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Público | Interface Web (Login, Consulta de Período e Upload Admin). |
| `POST` | `/api/auth/register` | Público | Cadastra usuário (`name`, `email`, `password`, `role`: `"admin"` ou `"cliente"`). |
| `POST` | `/api/auth/login` | Público | Autentica o usuário e retorna o `access_token` (JWT RS256). |
| `GET` | `/api/auth/verify` | Autenticado | Valida o token JWT enviado em `Authorization: Bearer <token>`. |
| `POST` | `/api/auth/logout` | Autenticado | Revoga o token atual na *blacklist* do MongoDB. |
| `POST` | `/api/fotos/upload` | Apenas `admin` | Recebe foto JPEG, extrai EXIF, roda YOLOv8 + Tesseract e salva no SeaweedFS (retorna `403` para `cliente`). |
| `GET` | `/api/consulta` | `cliente` ou `admin` | Consulta por período (`inicio` e `fim` ISO-8601) cruzando leituras do InfluxDB e fotos do SeaweedFS. |

---

## Fluxo de Trabalho no Git (Grupo)

- Nunca faça *commit* do arquivo `.env`.
- Trabalhe sempre em uma *branch* própria a partir da `master` atualizada (`feat/infra-auth`, `feat/visao-simulador`, `feat/consulta-frontend`).
- Ao abrir um *Pull Request*, confirme no topo da página que o destino aponta para **`LaisSMC/fastapi_mongodb` (`master`)**.

---

## Comandos Úteis

- **Ver logs de um serviço específico:** `docker compose logs -f vision-api` (ou `auth-api`, `nginx`, `seaweedfs`).
- **Parar todos os contêineres:** `docker compose down`
- **Resetar volumes e bancos locais:** `docker compose down -v`