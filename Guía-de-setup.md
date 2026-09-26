# Guía de setup

Cómo levantar el proyecto en local. Requiere **Node.js ≥ 20.12**.

## Desarrollo

La base es un proyecto Supabase en la nube, con migraciones aplicadas y catálogo cargado: no hay que levantar nada más.

```bash
npm install
cp .env.example .env.local   # en Windows (cmd): copy .env.example .env.local
npm run dev                  # http://localhost:3000
```

Completar `.env.local` con las claves del panel de Supabase (Project Settings → API keys):

```
NEXT_PUBLIC_SUPABASE_URL="https://<tu-proyecto>.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="sb_publishable_…"
SUPABASE_SERVICE_ROLE_KEY="sb_secret_…"
NEXT_PUBLIC_SITE_URL="http://localhost:3000"
```

Las claves de pagos y email pueden quedar vacías: los adapters usan simuladores.

**Nunca commitear `.env.local` ni compartir la secret key.**

⚠️ La secret key es la que empieza con `sb_secret_`. En el panel hay una clave del protocolo S3 de Storage que se le parece y no sirve: con esa falla todo lo que use service_role, incluida el alta de usuarios, y el error no dice que la clave esté mal.

### Verificar

- `http://localhost:3000/api/salud` debe responder `{"estado":"ok","base":"ok"}`.
- Panel interno: `http://localhost:3000/panel`. El staff no se auto-registra: las cuentas se crean desde `/panel/usuarios`.

## Tests (necesitan Docker)

Los tests **no** se corren contra la base de la nube: varios escriben con service_role y borran datos reales. `tests/db.ts` corta si las variables no apuntan a una base local.

```bash
npx supabase start        # Postgres + Auth locales
npx supabase db reset     # migraciones + seed
npm run seed:usuarios     # db reset borra los usuarios de auth
npm test
```

Sin base local, `npm test` saltea los tests de integración (incluido el anti-overbooking). En CI, `EXIGIR_DB=1` convierte esa ausencia en error.

## Scripts

| Script | Acción |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Build de producción |
| `npm run lint` | ESLint |
| `npm test` | Tests (Vitest) |
| `npm run typecheck` | Chequeo de tipos |
| `npm run seed:usuarios` | Crea el primer admin de una base nueva |

## Flujo de trabajo sugerido

1. Crear una rama desde `main`.
2. Antes de abrir el PR: `npm run typecheck`, `npm run lint` y `npm test` en verde.
3. Los cambios de arquitectura se registran como ADR en `docs/`.

Ver también: [[Home]].
