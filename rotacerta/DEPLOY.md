# 🚀 Deploy — RotaCerta

Guia para colocar em produção. Três opções principais.

---

## Opção 1: VPS própria (Docker) — recomendado

**Requisitos:** VPS com Ubuntu 22.04+, 2 vCPU, 2 GB RAM, Docker + Docker Compose.

### 1. Instalar Docker
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
```

### 2. Clonar o projeto
```bash
git clone <seu-repo> rotacerta
cd rotacerta
```

### 3. Configurar variáveis de ambiente
```bash
cp .env.example .env
nano .env
```

Ajuste **obrigatoriamente**:
```bash
POSTGRES_PASSWORD=<senha-forte>
JWT_SECRET=$(openssl rand -hex 32)
JWT_REFRESH_SECRET=$(openssl rand -hex 32)
VITE_API_URL=https://api.seudominio.com
VITE_SOCKET_URL=https://api.seudominio.com
CORS_ORIGIN=https://app.seudominio.com
```

### 4. Subir o stack completo
```bash
docker compose -f docker-compose.prod.yml up -d --build
```

Isso vai:
- Subir Postgres
- Buildar o backend, aplicar migrations Prisma automaticamente e rodar o seed (se `SEED_ON_START=true`)
- Buildar o frontend com as URLs de produção e servir via Nginx

### 5. Verificar
```bash
docker compose -f docker-compose.prod.yml ps
docker compose -f docker-compose.prod.yml logs -f backend
curl http://localhost:4000/health
```

### 6. Configurar HTTPS com Caddy (mais simples que Nginx+Certbot)

Crie `Caddyfile`:
```caddy
app.seudominio.com {
  reverse_proxy localhost:80
}

api.seudominio.com {
  reverse_proxy localhost:4000
}
```

Instale e ative:
```bash
sudo apt install -y caddy
sudo systemctl restart caddy
```

Caddy resolve certificado Let's Encrypt sozinho. Pronto! 🎉

---

## Opção 2: Render.com (mais simples, gratuito p/ começar)

### Backend (Web Service)
1. Novo **Web Service** → conecte o repositório
2. **Root Directory:** `backend`
3. **Build Command:** `npm install && npx prisma generate && npm run build`
4. **Start Command:** `npx prisma migrate deploy && npm start`
5. **Environment:**
   - `DATABASE_URL`: URL do Postgres do Render
   - `JWT_SECRET`, `JWT_REFRESH_SECRET`
   - `CORS_ORIGIN`: URL do frontend
   - `NODE_ENV=production`

### Banco (PostgreSQL)
1. **New → PostgreSQL** — copie a *Internal Database URL* e cole em `DATABASE_URL` acima.

### Frontend (Static Site)
1. Novo **Static Site** → mesmo repositório
2. **Root Directory:** `frontend`
3. **Build Command:** `npm install && npm run build`
4. **Publish Directory:** `dist`
5. **Environment:**
   - `VITE_API_URL`: URL do backend
   - `VITE_SOCKET_URL`: URL do backend
6. **Redirect Rule** (importante para SPA):
   - `/*` → `/index.html` → **Rewrite**

Após o primeiro deploy, execute o seed uma vez pelo shell do Render:
```bash
npm run seed
```

---

## Opção 3: Railway.app

1. **New Project → Deploy from GitHub**
2. Adicione um serviço **PostgreSQL** (variáveis são injetadas automaticamente)
3. Adicione um serviço **Backend** apontando para `/backend`
4. Adicione um serviço **Frontend** apontando para `/frontend` (usa o Dockerfile)
5. Configure `CORS_ORIGIN` no backend e `VITE_API_URL`/`VITE_SOCKET_URL` no frontend

O `docker-entrypoint.sh` cuida das migrations e do seed automaticamente.

---

## Requisitos de HTTPS

**Obrigatório em produção** porque:
- Service Worker do PWA só funciona em HTTPS
- `navigator.geolocation` só em HTTPS
- `<input capture>` para câmera exige HTTPS em iOS
- Cookies e tokens precisam de `Secure`

Use **Caddy** (VPS) ou o HTTPS automático do Render/Railway.

---

## Domínios sugeridos

- `app.seudominio.com` → frontend (PWA)
- `api.seudominio.com` → backend (REST + Socket.IO)

---

## Backups do banco

```bash
# Dump manual
docker exec rotacerta-db pg_dump -U rotacerta rotacerta > backup.sql

# Automatizar com cron (diário às 3h)
0 3 * * * docker exec rotacerta-db pg_dump -U rotacerta rotacerta | gzip > /backups/rotacerta-$(date +\%F).sql.gz
```

---

## Atualizar em produção

```bash
git pull
docker compose -f docker-compose.prod.yml up -d --build
```

O entrypoint aplica migrations Prisma incrementais automaticamente.

---

## Monitoramento sugerido

- **Logs:** `docker compose logs -f`
- **Uptime:** [UptimeRobot](https://uptimerobot.com) apontando para `https://api.seudominio.com/health`
- **Erros:** integre [Sentry](https://sentry.io) no backend e frontend
- **Performance:** [Grafana Cloud](https://grafana.com/products/cloud/) + Prometheus

---

## Checklist final antes de ir ao ar

- [ ] Trocar `JWT_SECRET` e `JWT_REFRESH_SECRET` por valores gerados com `openssl rand -hex 32`
- [ ] Trocar senha do Postgres
- [ ] Configurar HTTPS
- [ ] Configurar backups automáticos
- [ ] Testar login com as credenciais demo, depois **trocar as senhas** e criar seus usuários reais
- [ ] Configurar `CORS_ORIGIN` com o domínio real do frontend
- [ ] Desativar `SEED_ON_START` após a primeira execução se não quiser dados demo
