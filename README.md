# Portafolio — Carlos Stiven Mora

Sitio personal de una sola página (estático, sin build). Todo el HTML/CSS/JS vive en
[`public/index.html`](public/index.html). Bilingüe (ES/EN).

## Estructura

```
public/            # lo único que se publica
  index.html       # el sitio
  _headers         # cabeceras de seguridad + caché (Cloudflare Pages)
wrangler.toml      # config del proyecto de Cloudflare Pages
.github/workflows/ # CI: deploy automático en cada push a main
info/              # CVs .tex con datos personales — IGNORADO por git, nunca se publica
```

> `info/` y el HTML antiguo están en `.gitignore`: contienen correo/teléfono y **no**
> deben subirse ni desplegarse.

## Desarrollo local

No necesita build. Abre `public/index.html` en el navegador, o sirve la carpeta:

```bash
npx wrangler pages dev public
```

## Despliegue continuo (Cloudflare Pages)

Elige **una** de las dos vías. Las dos hacen deploy en cada push a `main`.

### Opción A — Integración Git de Cloudflare (recomendada, sin secretos)

1. Sube el repo a GitHub/GitLab.
2. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
3. Selecciona el repo y configura:
   - **Build command:** *(vacío)*
   - **Build output directory:** `public`
4. Save & Deploy. Listo: cada push a `main` se publica solo; los demás branches/PR
   generan *preview deployments*.

Si usas esta vía, puedes borrar `.github/workflows/deploy.yml` (no hace falta).

### Opción B — GitHub Actions (incluida en este repo)

El workflow `.github/workflows/deploy.yml` despliega con `wrangler`. Necesita 2 secretos
del repo (**Settings → Secrets and variables → Actions**):

| Secreto | Dónde sacarlo |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | Cloudflare dashboard → My Profile → API Tokens → *Create Token* → plantilla **Edit Cloudflare Workers** (o permiso *Cloudflare Pages: Edit*). |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare dashboard → Workers & Pages (barra lateral derecha: *Account ID*). |

Crea una vez el proyecto de Pages (mismo nombre que `wrangler.toml`, `carlos-mora-portfolio`):
en el dashboard como proyecto de **Direct Upload**, o con:

```bash
npx wrangler pages project create carlos-mora-portfolio --production-branch=main
```

Luego, cada push a `main` ejecuta el workflow y publica `public/`.

## Notas

- El sitio usa Google Fonts (Gloock + Hanken Grotesk); el `Content-Security-Policy` de
  `_headers` ya los permite.
- Respeta `prefers-reduced-motion` y es accesible (contraste AA).
# personal-page
