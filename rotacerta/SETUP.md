# ⚡ Setup rápido — RotaCerta

## 1. Pré-requisitos

- Node.js **20+** (`node -v`)
- npm **10+** (`npm -v`)
- Docker + Docker Compose (`docker -v`)

## 2. Clonar / extrair projeto

```bash
cd rotacerta
```

## 3. Subir o PostgreSQL

```bash
docker compose up -d
# Verifique:
docker ps
```

O banco fica disponível em `localhost:5432` (user `rotacerta`, senha `rotacerta`, db `rotacerta`).

## 4. Backend

```bash
cd backend
cp .env.example .env
npm install
npx prisma generate
npx prisma migrate dev --name init
npm run seed      # cria usuários demo + clientes + rotas
npm run dev       # inicia em http://localhost:4000
```

Endpoints úteis:
- Health: http://localhost:4000/health
- API: http://localhost:4000/api/*
- Uploads: http://localhost:4000/uploads/*

## 5. Frontend

Em outro terminal:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev       # http://localhost:5173
```

## 6. Login

| Perfil | E-mail | Senha |
|---|---|---|
| Admin | `admin@rotacerta.app` | `admin123` |
| Motorista | `motorista@rotacerta.app` | `motorista123` |
| Motorista 2 | `ana@rotacerta.app` | `motorista123` |

## 7. Instalar como PWA

- **Chrome/Edge desktop:** clique no ícone de instalação na barra de endereço
- **Android:** menu → "Adicionar à tela inicial"
- **iOS Safari:** compartilhar → "Adicionar à tela de início"

## 8. Testar offline

1. Abra o app do motorista
2. Chrome DevTools → Application → Service Workers → *Offline*
3. Faça uma entrega (arrive/complete/fail) — verá a mensagem "sem conexão, salvo para sincronização"
4. Volte online → dados são enviados automaticamente

## 9. Comandos úteis

```bash
# Backend
npm run dev            # dev com hot-reload
npm run build          # compila TS
npm start              # produção
npm run prisma:studio  # UI do banco

# Frontend
npm run dev            # vite dev
npm run build          # build de produção
npm run preview        # servir o build
```

## 10. Estrutura final

```
rotacerta/
├── backend/         (API Express + Prisma + Socket.IO)
├── frontend/        (PWA React + Vite + Tailwind)
├── docs/            (Documentação técnica)
├── docker-compose.yml
├── README.md
└── SETUP.md
```

## Troubleshooting

- **Prisma erro P1001** — Postgres não está pronto. Rode `docker compose logs postgres`.
- **CORS bloqueado** — verifique `CORS_ORIGIN` no `.env` do backend.
- **Mapa não carrega** — verifique se `leaflet.css` está carregando (`index.html`).
- **GPS não funciona** — HTTPS ou `localhost` são obrigatórios; conceda permissão no navegador.
