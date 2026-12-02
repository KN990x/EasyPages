# Documentación de EasyPages

[English](en.md)

## Instalación rápida con Docker

Necesitas Docker Compose y un token de API de Cloudflare con permiso para editar Pages. Cinco
comandos y el panel está en marcha:

```bash
mkdir easypages && cd easypages
curl -fsSL -o docker-compose.yml https://raw.githubusercontent.com/KN990x/EasyPages/main/docker-compose.yml
curl -fsSL -o .env.example https://raw.githubusercontent.com/KN990x/EasyPages/main/.env.example
cp .env.example .env
docker compose up -d --pull always
```

Edita `.env` antes del último comando: `CF_API_TOKEN` es la única variable obligatoria.

No hace falta clonar el repositorio. Compose descarga una imagen fijada en GHCR, monta
`./easypages-data:/data` y añade un healthcheck en `/api/health`. Tu cuenta y el secreto de
sesión viven en ese volumen. El contenedor corre como uid 1000, así que si creaste la carpeta
como root, ejecuta `chown -R 1000:1000 ./easypages-data`.

Después abre `http://tu-servidor:8002`.

## El token de API de Cloudflare

Crea un token personalizado en [Cloudflare Dashboard → My Profile → API Tokens](https://dash.cloudflare.com/profile/api-tokens)
con un único permiso:

- `Account` → `Cloudflare Pages` → `Edit`

Con eso basta. **No tienes que buscar tu account ID**: se deduce del propio token, igual que
hacen el SDK oficial de Cloudflare y Wrangler. Solo tendrás que definir `CF_ACCOUNT_ID` si el
token da acceso a más de una cuenta, que es el único caso que la deducción no puede resolver
— los logs del servidor lo dicen y listan los identificadores entre los que elegir.

## Crea tu cuenta

La primera vez que abras la aplicación verás el asistente de configuración. **Crea tu cuenta
enseguida.**

No hay usuario ni contraseña en `.env`, y ninguna variable de entorno puede crear, sustituir ni
saltarse la cuenta. Hasta que la cuenta exista, cualquiera que llegue a ese puerto puede
crearla, así que no dejes una instancia recién levantada expuesta y sin atender. El modelo
completo está en [SECURITY.md](https://github.com/KN990x/EasyPages/blob/main/SECURITY.md).

## Variables de entorno

Solo la primera es obligatoria; el resto tiene un valor por defecto que funciona.

| Variable | Por defecto | Qué hace |
| --- | --- | --- |
| `CF_API_TOKEN` | — | **Obligatoria.** Token de API de Cloudflare con `Cloudflare Pages: Edit`. |
| `CF_ACCOUNT_ID` | deducido | Solo si el token llega a más de una cuenta. |
| `EASYPAGES_DATA_DIR` | `/data` (Docker), `./data` (código) | Dónde viven el fichero de credenciales y el secreto de sesión. Docker ya lo define. |
| `PORT` | `8002` | Puerto en el que escucha el proceso Node. |
| `BIND_HOST` | `127.0.0.1` | Interfaz de escucha. La imagen Docker pone `0.0.0.0` para que Compose publique el puerto. |
| `SESSION_SECRET` | generado | Opcional, de al menos 32 caracteres. Si no se define, se crea en `EASYPAGES_DATA_DIR`. |
| `SESSION_COOKIE_SECURE` | `false` | Ponlo a `true` si terminas HTTPS delante del contenedor. |
| `TRUST_PROXY` | `false` (Compose) | Ponlo a `1` (un salto de confianza) detrás de un proxy inverso. Desde el código, por defecto es `1`. |

La lista de referencia es [`.env.example`](https://github.com/KN990x/EasyPages/blob/main/.env.example).

## HTTPS y proxy inverso

Los datos de sesión van en una **cookie firmada** (`easypages_sid`), no en una carpeta de
sesión del servidor, así que escalar a varias réplicas no necesita sesiones pegajosas.

- **HTTP plano (por defecto):** `SESSION_COOKIE_SECURE=false`, tal y como viene.
- **HTTPS terminado delante:** pon `SESSION_COOKIE_SECURE=true`.
- **Detrás de un proxy inverso:** pon `TRUST_PROXY=1` en `.env` (un salto de confianza para
  cabeceras reenviadas y límites de peticiones), y que solo ese proxy ponga `X-Forwarded-For`.
- **Node expuesto directamente:** deja `TRUST_PROXY=false`, el valor por defecto de Compose; de
  lo contrario el límite de peticiones se puede falsear con cabeceras reenviadas. Desde el
  código el valor por defecto es `1`, así que defínelo.

## Ejecutar desde el código

Usa **Node.js 26 o superior**, la misma major que la imagen Docker y el CI de releases. Con
[nvm](https://github.com/nvm-sh/nvm), `nvm use` lo coge de `.nvmrc`. Desde Node 25 ya no viene
Corepack, así que instálalo antes:

```bash
npm install -g corepack
corepack enable
pnpm install --frozen-lockfile
```

Crea `.env` a partir de `.env.example` con tu token de Cloudflare. Los datos locales
(credencial y secreto de sesión) van a `./data` por defecto. Para una ejecución parecida a
producción:

```bash
pnpm run build
pnpm start
```

En desarrollo activo:

- `pnpm run dev` — Express en el puerto `8002` (modo watch).
- `pnpm run dev:ui` — Vite en `5173`, con proxy de `/api`, `/login` y `/logout` a `http://localhost:8002`.
- `pnpm run lint` y `pnpm test` — ESLint y después las suites de backend (`node:test`) y
  frontend (vitest). Ejecuta antes `pnpm run build`.

Hay un `Makefile` con los mismos objetivos: `make setup`, `make dev`, `make lint`, `make test`,
`make clean-data`.

## ¿Has perdido la contraseña?

No hay correo de recuperación. Detén la aplicación, borra el fichero de credenciales y arranca
de nuevo: vuelve el asistente.

```bash
docker compose down
rm ./easypages-data/credentials.json
docker compose up -d
```

Con el repositorio clonado el fichero está en `./data/credentials.json`, o ejecuta
`make clean-data`.

## El modelo de seguridad, en corto

- **Sin servidores de terceros.** EasyPages habla directamente con la API de Cloudflare desde
  tu máquina.
- **Tu token de API se queda en tu `.env`**, junto al contenedor. La cuenta de operador se
  guarda hasheada en `credentials.json` dentro del volumen de datos.
- **Una única cuenta de operador**, creada desde el navegador y guardada con hash en el volumen
  de datos.
- **Cookie de sesión firmada**, login con límite de intentos y tokens CSRF en cada petición que
  modifica algo.
- **Apache-2.0**: lee el código, audítalo, bifúrcalo.

El detalle completo, con la checklist de hardening y los límites conocidos, está en
[SECURITY.md](https://github.com/KN990x/EasyPages/blob/main/SECURITY.md).

## Y a partir de aquí

- [Repositorio](https://github.com/KN990x/EasyPages) — código y releases (archivado, solo lectura).
- [CONTRIBUTING.md](https://github.com/KN990x/EasyPages/blob/main/CONTRIBUTING.md) — estructura
  del repositorio, límites arquitectónicos y proceso de release.
