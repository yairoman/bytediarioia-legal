# bytediarioia-legal

Términos del servicio y Política de privacidad de **Byte Diario Publicador** (las piden TikTok, Meta y Google para registrar las apps).

| Página | GitHub Pages |
|---|---|
| Inicio | https://yairoman.github.io/bytediarioia-legal/ |
| Términos | https://yairoman.github.io/bytediarioia-legal/terminos.html |
| Privacidad | https://yairoman.github.io/bytediarioia-legal/privacidad.html |

Las páginas están en `docs/` (GitHub Pages publica esa carpeta).

## Servidor propio con Docker

```bash
cp .env.example .env      # opcional: cambia PUERTO (por defecto 8080)
docker compose up -d
```

- http://localhost:8080/ · `/terminos` · `/privacidad` (también con `.html`)
- nginx:alpine, archivos montados en solo lectura; editar `docs/*.html` se refleja sin reiniciar.
- Detener: `docker compose down`. Estado: `docker compose ps` (incluye healthcheck).

Para exponerlo en internet ponlo detrás de un proxy con HTTPS (Caddy, Traefik, Nginx Proxy Manager o Cloudflare Tunnel): TikTok y Meta exigen ligas `https://`.
