# FlopFlag

Plataforma de gerenciamento e avaliação de Feature Flags, inspirada no Flagsmith. Projeto de estudo de Go, arquitetura de software e Design Patterns.

> Em construção.

## Estrutura

```text
flopflag/
├── backend/             API em Go (monólito modular)
├── frontend/            Painel em React + Vite + TypeScript + shadcn/ui
└── docker-compose.yml   PostgreSQL para desenvolvimento
```

## Como rodar

```bash
docker compose up -d postgres
```

| Serviço | Porta |
|---|---:|
| Go API | 8080 |
| React + Vite | 5173 |
| PostgreSQL | 5432 |
