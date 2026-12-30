# Dashboard de tráfego — Trader Lucrativo

Dashboard de controle do funil VSL de Hermann Greb. A página pública fica em
<https://gabriellemos1.com.br/dash-trader-lucrativo/>.

## Fontes somente leitura

- Meta: abas `QUERIES DTL | META` (a partir de 26/11/2026) e
  `QUERIES DTL RETROATIVO` (até 25/11/2026), planilha
  `1F8J_omHS6dB7mmW6uFBpDSNR1Mg4ba5V-5VYlcnRMc4`.
- Compradores: somente `hotmart`, gid `1313255428`, planilha
  `1_Er3ILbAY4ntIWL6Dxw_bvqDSqDfl36yAquz_RkbBOE`.
- A leitura tenta CSV e troca automaticamente para gviz se o Google entregar
  login/401. O código nunca grava nas planilhas.

Colunas Meta: Day, Campaign Name, Ad Set Name, Ad Name, Amount Spent,
Impressions, Link Clicks, Landing Page Views, Checkouts Initiated, Reach.

Colunas Hotmart: Data, Produto, Nome, Telefone, Email, UTM Source, UTM Medium,
UTM Campaign, UTM Content, Status, Faturamento, SCK, SRC, Source, Campaign,
Medium, content. Os campos legados Source/Campaign/Medium/content são ignorados.

## Regras centrais

- Compra paga = status `APPROVED`. `COMPLETED` é ignorado para evitar duplicar
  a mesma venda. O teste de 2017 também é descartado.
- Front: Trader Lucrativo - Método Hermann Greb; upsell: DNA Expert 6 meses;
  downsell: DNA Expert 3 meses; ascensão: Sala Educacional DNA do Trader.
- A atribuição usa o par UTM Campaign + UTM Content (este último é o Ad Name),
  com normalização, resolução de cortes e herança de atribuição pós-front por
  e-mail. A planilha tem 353 correspondências exatas de UTM Content em 367
  compras DTL `APPROVED` observadas na verificação inicial.
- Fator do imposto: 1,1385. Meta de ROAS: 2,0. CAC meta: R$ 148,50.
- A página é pública: nomes, e-mails e localização são reduzidos/mascarados no
  build. Não publique CSV nem planilhas nesta pasta.

## Build local

```bash
python build/build.py --out /tmp/dash-trader-lucrativo/index.html
node --check build/app.js
python build/gerar_relatorios.py --out build/relatorios_metrics.json
```

O build do GitHub Actions busca as planilhas e publica o diretório do site
inteiro, preservando as outras páginas já existentes em `scd`.

## IA Insights

O Worker está em `ia-worker/worker.js`. `IA_WORKER_URL` permanece vazio até
existirem os quatro secrets do GitHub Actions e o Worker Cloudflare ser
publicado. Sem essa URL, as outras páginas do dashboard continuam disponíveis.
