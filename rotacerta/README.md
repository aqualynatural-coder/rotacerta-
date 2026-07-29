# 🚚 RotaCerta

> **Sistema PWA de Gestão de Entregas em Tempo Real**
> *Sua rota, sua entrega, seu controle.*

Sistema **completo e pronto para produção** para gerenciamento de entregas, com dois perfis (Administrador/Escritório e Motorista), rastreamento GPS em tempo real, funcionamento offline, foto de prova, histórico e relatórios.

---

## 🚀 Publicar em produção (1 comando)

```bash
cp .env.example .env   # ajuste JWT_SECRET, senhas, URLs
docker compose -f docker-compose.prod.yml up -d --build
```

Pronto. O sistema completo (Postgres + backend + frontend) sobe, aplica migrations, roda seed e fica disponível em:
- **App:** http://localhost (porta 80)
- **API:** http://localhost:4000

Para produção com domínio + HTTPS, veja [DEPLOY.md](./DEPLOY.md).

---

## 🧪 Rodar em desenvolvimento

```bash
# 1. Banco
docker compose up -d

# 2. Backend (terminal 1)
cd backend && cp .env.example .env && npm install \
  && npx prisma migrate dev --name init && npm run seed && npm run dev

# 3. Frontend (terminal 2)
cd frontend && cp .env.example .env && npm install && npm run dev
```

Acesse http://localhost:5173

---

## 🔑 Credenciais Demo

| Perfil | E-mail | Senha |
|---|---|---|
| 👔 Administrador | `admin@rotacerta.app` | `admin123` |
| 🚚 Motorista | `motorista@rotacerta.app` | `motorista123` |
| 🚚 Motorista 2 | `ana@rotacerta.app` | `motorista123` |

---

## 🧩 Stack

| Camada | Tecnologias |
|---|---|
| **Frontend PWA** | React 18, TypeScript, Vite, TailwindCSS, React Router v6, TanStack Query, Zustand, Leaflet + OpenStreetMap, Socket.IO Client, Dexie (IndexedDB), Workbox |
| **Backend** | Node.js 20, Express, TypeScript, Prisma ORM, Socket.IO, JWT, bcrypt, Zod, Multer |
| **Banco** | PostgreSQL 16 |
| **Infra** | Docker Compose, Nginx (frontend), multi-stage builds |

---

## 📂 Estrutura

```
rotacerta/
├── backend/                    API REST + Socket.IO + Prisma
│   ├── Dockerfile              build produção
│   ├── docker-entrypoint.sh    migrate + seed + start
│   ├── prisma/                 schema + seed
│   └── src/
│       ├── routes/             auth, users, drivers, customers, routes,
│       │                       deliveries, locations, reports, notifications
│       ├── middleware/         auth (JWT + RBAC), errorHandler
│       ├── sockets/            handlers Socket.IO com auth
│       └── utils/              jwt, audit
├── frontend/                   PWA React
│   ├── Dockerfile              build + Nginx
│   ├── nginx.conf              cache imutável + SPA fallback
│   ├── public/                 manifest, ícones 192/512/maskable
│   └── src/
│       ├── components/         ProtectedRoute, OfflineBanner, StatusBadge
│       ├── pages/
│       │   ├── Login.tsx       login + demo buttons
│       │   ├── NotFound.tsx    404
│       │   ├── admin/          Dashboard, Motoristas, Clientes, Rotas,
│       │   │                   RouteDetail (trajeto), Entregas, Relatórios
│       │   └── driver/         Home, Perfil, DeliveryDetail, Complete, Fail
│       ├── stores/             auth.store, theme.store (Zustand persist)
│       ├── services/           api (axios+refresh), socket, offlineQueue (Dexie)
│       └── types/              Tipagens TS
├── docker-compose.yml          dev (só Postgres)
├── docker-compose.prod.yml     produção completa
├── .env.example
├── README.md
├── SETUP.md                    guia de desenvolvimento
├── DEPLOY.md                   guia de produção
└── docs/ARQUITETURA.md         diagramas + fluxos
```

---

## ✨ Funcionalidades entregues

### 👔 Administrador
- Dashboard em tempo real (mapa Leaflet + KPIs + alertas)
- CRUD completo de motoristas, clientes, rotas, entregas
- Atribuição de motorista a rotas com múltiplas entregas
- **Rastreamento GPS ao vivo** de todos os motoristas via Socket.IO
- **Página de detalhe da rota** com trajeto histórico desenhado no mapa
- Alertas em tempo real (chegada, conclusão, falha)
- Histórico completo e **relatórios com export CSV**
- Tema claro/escuro
- Responsivo (sidebar retrátil em mobile)

### 🚗 Motorista
- Login simplificado com botões de demo
- Home com KPIs do dia (total / concluídas / restantes)
- Lista de entregas ordenadas por sequência
- Detalhe da entrega com **mapa + botões Google Maps / Waze / Ligar**
- Fluxo completo: Iniciar → Cheguei → Confirmar/Falha
- **Câmera nativa** para foto de prova (`capture="environment"`)
- Registrar falha com 5 motivos predefinidos + observação
- Página de perfil com dados e logout
- **100% offline-first:** GPS enfileirado + ações com Blob de foto
- Sincronização automática ao voltar online
- Botões grandes touch-friendly

### 🌐 PWA
- Instalável Android / iOS / Desktop
- Manifest com ícones 192, 512, maskable e shortcuts
- Service Worker via Workbox:
  - **Precache** do app shell
  - **StaleWhileRevalidate** para tiles do OSM (mapa offline)
  - **NetworkFirst** para `/api` com timeout de 5s
- Fila IndexedDB (Dexie) para pings GPS e ações críticas
- Banner amarelo automático quando offline

### 🔒 Segurança
- JWT access (15min) + refresh (7d) com rotação
- bcrypt 12 rounds
- RBAC por middleware (`requireRole`)
- Motorista só vê suas próprias entregas
- Rate limit em `/api/auth/*`
- Helmet + CORS restrito por env
- Validação Zod em 100% dos bodies
- Consentimento explícito de geolocalização
- Logs de auditoria imutáveis em `AuditLog`

---

## 📄 Guias

- [SETUP.md](./SETUP.md) — desenvolvimento local
- [DEPLOY.md](./DEPLOY.md) — produção (VPS / Render / Railway)
- [docs/ARQUITETURA.md](./docs/ARQUITETURA.md) — diagramas e fluxos

---

## 📄 Licença

MIT © 2026 — RotaCerta
