# IA Insights

O código do Worker e a configuração Wrangler estão em `ia-worker/`. O Worker
é publicado pelo workflow `.github/workflows/deploy-worker.yml` na raiz do
repositório `gblemosf/scd`.

Configure estes GitHub Actions Secrets antes de publicar:

- `CLOUDFLARE_API_TOKEN` — Workers Scripts e Workers KV Storage: Edit.
- `CLOUDFLARE_ACCOUNT_ID` — identificador da conta Cloudflare.
- `ANTHROPIC_API_KEY` — chave usada somente no Worker.
- `INSIGHTS_PASSWORD` — senha exigida apenas para gerar novos insights.

Depois execute manualmente `Deploy IA Worker` na branch `main`. O workflow
provisiona o KV quando permitido e faz deploy do Worker. Configure a URL pública
do Worker em `build/config.py` → `IA_WORKER_URL` e execute um novo build. Até
que isso seja feito, a aba IA Insights informa que está desativada; nenhum
segredo é inserido no repositório.
