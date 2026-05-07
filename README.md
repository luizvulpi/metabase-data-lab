# Metabase Data Lab

Ambiente completo de dados construído com Docker, WSL2 e Metabase, simulando uma arquitetura moderna de análise de dados.

---

# 📌 Objetivo

Este projeto tem como objetivo criar um laboratório profissional de dados contendo:

- Metabase
- MySQL
- Oracle XE
- PostgreSQL
- Docker Compose
- WSL2
- DBeaver
- VSCode

Tudo funcionando de forma isolada, reproduzível e versionada.

---

# 🏗️ Arquitetura do Ambiente

```text
Windows 10
│
├── WSL2 Ubuntu
│   │
│   ├── Docker Engine
│   │
│   ├── MySQL Container
│   │
│   ├── Oracle XE Container
│   │
│   ├── PostgreSQL Container
│   │
│   ├── Metabase MySQL
│   │
│   └── Metabase Oracle
│
└── VSCode + DBeaver
```

---

# 🚀 Tecnologias Utilizadas

| Tecnologia | Objetivo |
|---|---|
| Docker | Containerização |
| Docker Compose | Orquestração |
| WSL2 | Ambiente Linux |
| Metabase | BI e Analytics |
| MySQL 8 | Banco relacional |
| Oracle XE | Banco corporativo |
| PostgreSQL | Banco interno do Metabase |
| DBeaver | Client SQL |
| VSCode | Desenvolvimento |

---

# 📂 Estrutura do Projeto

```text
metabase-data-lab/
│
├── mysql-stack/
├── oracle-stack/
├── docs/
├── scripts/
├── sql/
├── README.md
├── .gitignore
└── .env.example
```

---

# ⚙️ Pré-requisitos

Antes de iniciar:

- Windows 10/11
- WSL2 instalado
- Ubuntu no WSL
- Docker instalado no WSL
- Git instalado
- VSCode
- DBeaver

---

# 🔧 Como subir o ambiente

## Clonar projeto

```bash
git clone https://github.com/SEU_USUARIO/metabase-data-lab.git
```

---

## Entrar na pasta

```bash
cd metabase-data-lab
```

---

## Subir containers

```bash
docker compose -f mysql-stack/docker-compose.yml up -d

docker compose -f oracle-stack/docker-compose.yml up -d
```

---

# 🌐 Acessos

## Metabase MySQL

```text
http://localhost:3000
```

---

## Metabase Oracle

```text
http://localhost:3001
```

---

# 🔐 Variáveis de ambiente

Criar arquivos `.env` baseados no `.env.example`.

---

# 🧠 Conceitos aplicados

- Containerização
- Redes Docker
- Persistência de dados
- Banco interno do Metabase
- Versionamento
- Infraestrutura reproduzível
- Arquitetura de dados

---

# 📌 Melhorias futuras

- Nginx Reverse Proxy
- HTTPS
- GitHub Actions
- Backup automatizado
- Monitoramento
- Airflow
- dbt
- Data Warehouse

---

# 👨‍💻 Autor

Luiz Vulpi
