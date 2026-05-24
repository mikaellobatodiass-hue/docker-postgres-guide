# 🐳 Docker + PostgreSQL Guide

Guia prático para subir um container PostgreSQL usando Docker e Docker Compose.

---

## 📋 Pré-requisitos

- [Docker](https://www.docker.com/get-started) instalado
- [Docker Compose](https://docs.docker.com/compose/install/) instalado

Verifique se está instalado:

```bash
docker --version
docker compose --version
```

---

## 🚀 Subindo PostgreSQL com Docker

### Opção 1 — Comando direto

```bash
docker run --name postgres-db \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=admin123 \
  -e POSTGRES_DB=meu_banco \
  -p 5432:5432 \
  -d postgres
```

| Parâmetro           | Descrição                   |
| ------------------- | --------------------------- |
| `--name`            | Nome do container           |
| `POSTGRES_USER`     | Usuário do banco            |
| `POSTGRES_PASSWORD` | Senha do banco              |
| `POSTGRES_DB`       | Nome do banco de dados      |
| `-p 5432:5432`      | Porta local:porta container |
| `-d`                | Roda em segundo plano       |

---

### Opção 2 — Docker Compose (recomendado)

Crie um arquivo `docker-compose.yml`:

```yaml
version: "3.8"

services:
  postgres:
    image: postgres:15
    container_name: postgres-db
    restart: always
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin123
      POSTGRES_DB: meu_banco
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Sobe o container:

```bash
docker compose up -d
```

Para o container:

```bash
docker compose down
```

---

## 🔌 Conectando no banco

### Via terminal (psql)

```bash
docker exec -it postgres-db psql -U admin -d meu_banco
```

### Via DBeaver / TablePlus / pgAdmin

| Campo   | Valor       |
| ------- | ----------- |
| Host    | `localhost` |
| Porta   | `5432`      |
| Usuário | `admin`     |
| Senha   | `admin123`  |
| Banco   | `meu_banco` |

---

## 🛠️ Comandos úteis

```bash
# Ver containers rodando
docker ps

# Ver logs do container
docker logs postgres-db

# Parar o container
docker stop postgres-db

# Iniciar o container
docker start postgres-db

# Remover o container
docker rm postgres-db

# Ver volumes
docker volume ls

# Remover volume (apaga os dados!)
docker volume rm postgres_data
```

---

## 🔗 Conectando com Python (psycopg2)

```python
import psycopg2

conn = psycopg2.connect(
    host="localhost",
    port=5432,
    database="meu_banco",
    user="admin",
    password="admin123"
)

cursor = conn.cursor()
cursor.execute("SELECT version();")
print(cursor.fetchone())
conn.close()
```

---

## 🔗 Conectando com Node.js (pg)

```javascript
const { Pool } = require("pg");

const pool = new Pool({
  host: "localhost",
  port: 5432,
  database: "meu_banco",
  user: "admin",
  password: "admin123",
});

pool.query("SELECT NOW()", (err, res) => {
  console.log(res.rows[0]);
  pool.end();
});
```

---

## 📁 Estrutura recomendada do projeto

```
meu-projeto/
├── docker-compose.yml
├── .env
└── src/
```

Usando `.env` para não expor credenciais:

```env
POSTGRES_USER=admin
POSTGRES_PASSWORD=admin123
POSTGRES_DB=meu_banco
```

`docker-compose.yml` com `.env`:

```yaml
version: "3.8"

services:
  postgres:
    image: postgres:15
    container_name: postgres-db
    restart: always
    env_file:
      - .env
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

---

## 📚 Referências

- [Documentação oficial do Docker](https://docs.docker.com/)
- [Imagem oficial do PostgreSQL no Docker Hub](https://hub.docker.com/_/postgres)
- [Documentação do Docker Compose](https://docs.docker.com/compose/)

---

<div align="center">
  Feito por <a href="https://github.com/mikaellobatodiass-hue">Mikael Dias</a>
</div>
