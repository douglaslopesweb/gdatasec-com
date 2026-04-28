# gdatasec.com

Site institucional Gdatasec — Adequação LGPD/RGPD, DPO as a Service, pentest 80% manual e GRC.

## Estrutura

- `index.html` — landing single-page (Inter + JetBrains Mono, CSS inline)
- `_headers` — headers HTTP (Cloudflare Pages)
- `robots.txt` — Allow all + sitemap
- `sitemap.xml` — apenas `/` por enquanto (pt-PT, en, es ainda não existem como rotas)

## Deploy (Cloudflare Pages — direct upload)

1. Dashboard Cloudflare → Workers & Pages → Pages → Create → **Direct Upload**.
2. Nome do projeto: `gdatasec-com`
3. Arrasta a pasta inteira `C:\Users\dougl\Documents\gdatasec-com\`
4. Após o deploy, em **Custom domains** adiciona `gdatasec.com` e `www.gdatasec.com`.

## Deploy alternativo (Wrangler CLI)

```powershell
cd "C:\Users\dougl\Documents\gdatasec-com"
npx wrangler pages deploy . --project-name gdatasec-com
```

## Observações

- Site standalone (não é satélite SEO do intrus.io).
- Link externo para diagnóstico: `https://diagnosticolgpdrgpdgdatasec.netlify.app/`
- Subdomínio referenciado: `diagnostico-clinica.gdatasec.com` (precisa configurar separadamente)
- Hreflang aponta para `/pt-pt/`, `/en/`, `/es/` que ainda não existem — criar versões antes de submeter ao Search Console.
