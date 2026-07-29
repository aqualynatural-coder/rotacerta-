# 🏗️ Arquitetura — RotaCerta

## Diagrama de alto nível

```
┌──────────────────────────────────────────────────────────────────┐
│                       CLIENTE (PWA)                              │
│                                                                  │
│  ┌───────────────┐   ┌───────────────┐   ┌───────────────┐       │
│  │  Admin (Web)  │   │  Motorista    │   │ Service Worker│       │
│  │  Dashboard    │   │  Mobile-first │   │  Workbox      │       │
│  └───────┬───────┘   └───────┬───────┘   └───────┬───────┘       │
│          │                   │                   │               │
│          └───────────┬───────┴───────────────────┘               │
│                     │                                            │
│              React + Zustand + TanStack Query                    │
│                     │                                            │
│      ┌──────────────┼──────────────┐                             │
│      │              │              │                             │
│    Axios       Socket.IO       Dexie (IndexedDB)                 │
│  (REST API)   (real-time)     (offline queue)                    │
└──────┼──────────────┼──────────────┼─────────────────────────────┘
       │              │              │
       │              │              └──→ sync on reconnect
       ▼              ▼
┌──────────────────────────────────────────────────────────────────┐
│                       SERVIDOR (Node.js)                         │
│                                                                  │
│  ┌───────────────┐   ┌───────────────┐   ┌───────────────┐       │
│  │  Express REST │   │   Socket.IO   │   │   Middlewares │       │
│  │   /api/*      │   │  rooms: admin,│   │ Auth JWT, RBAC│       │
│  │               │   │  driver:{id}  │   │ Helmet, CORS  │       │
│  └───────┬───────┘   └───────┬───────┘   └───────┬───────┘       │
│          └────────┬──────────┴───────────────────┘               │
│                   │                                              │
│                Prisma ORM                                        │
└───────────────────┼──────────────────────────────────────────────┘
                    │
                    ▼
              ┌──────────────┐
              │  PostgreSQL  │
              │      16      │
              └──────────────┘
```

## Fluxos principais

### 1. Login e roteamento por perfil
`Login → POST /api/auth/login → recebe accessToken + refreshToken → decide destino:`
- `ADMIN` → `/admin` (dashboard)
- `DRIVER` → `/motorista` (home)

### 2. Rastreamento GPS em tempo real
```
Motorista (navigator.geolocation.watchPosition)
   → emit "driver:location" via Socket.IO
   → backend persiste em LocationPing
   → broadcast para sala "admin"
   → Dashboard atualiza marcador do motorista no mapa
```
Se offline: `Dexie` armazena os pings, e ao reconectar envia em lote via `POST /api/locations/ping/batch`.

### 3. Fluxo de entrega
```
ASSIGNED
   │  motorista toca "Iniciar entrega"
   ▼
IN_TRANSIT   ← ← rastreamento GPS ativo
   │  motorista toca "Cheguei" (envia lat/lng)
   ▼
ARRIVED      ← ← notificação para admin
   ├─ "Confirmar entrega" → foto + notes + geo → COMPLETED
   └─ "Registrar falha"   → code + notes       → FAILED
```

### 4. Sincronização offline
- Pings de GPS → tabela `offlineDB.pings`
- Ações (arrive/complete/fail) → tabela `offlineDB.actions` (com Blob da foto)
- Evento `window.online` → `syncQueues()` envia tudo em ordem

## Segurança
- JWT access (15min) + refresh (7d) armazenados em `zustand-persist`
- `authRequired` valida Bearer em todas as rotas `/api/*` (exceto `/auth/login|refresh`)
- `requireRole(ADMIN)` protege endpoints administrativos
- Motorista só enxerga entregas onde `driverId = seu driver.id`
- Rate limit em `/api/auth/*` (30 req / 15 min)
- Helmet, CORS restrito, Zod validando 100% dos bodies
- Consentimento de geolocalização: o navegador solicita antes de `watchPosition`
- Todas as ações críticas registradas em `AuditLog`

## Estratégia de cache PWA
| Rota | Estratégia | Motivo |
|---|---|---|
| App shell (JS/CSS/HTML) | Precache | offline instantâneo |
| Tiles OSM | StaleWhileRevalidate (30d) | mapa funciona offline após 1ª visita |
| `/api/*` | NetworkFirst (5s timeout) | dados frescos mas com fallback |
| Fotos de prova (upload) | Fila IndexedDB | não perder mesmo sem sinal |
