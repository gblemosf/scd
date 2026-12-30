# Projeto DTL — referências operacionais

## Objetivo

Dashboard de controle de tráfego pago do funil VSL Trader Lucrativo, de Hermann
Greb. Produção: `https://gabriellemos1.com.br/dash-trader-lucrativo/`.

## Fonte de verdade

Leia primeiro `AGENTS.md`, `README.md` e `build/config.py`. Regras de cálculo e
atribuição são implementadas em `build/build.py`; apresentação e métricas de
navegador ficam em `build/template.html`, `build/app.js` e arquivos CSS.

As planilhas são somente leitura. Em Meta, a aba atual vale a partir de
26/11/2026 e a retroativa vale até 25/11/2026. A aba Hotmart é apenas `hotmart`,
com status `APPROVED`; ignorar campos de rastreio legado e teste de 2017.
`UTM Campaign` casa com `Campaign Name`, `UTM Medium` com `Ad Set Name` e
`UTM Content` com `Ad Name`.

## Validação

```bash
python3 build/build.py --out /tmp/dtl/index.html
node --check build/app.js
python3 build/gerar_relatorios.py --out build/relatorios_metrics.json
```

O workflow de Pages publica o conteúdo completo do repositório e gera a
dashboard no subdiretório `dash-trader-lucrativo/`. O workflow de métricas
commita apenas estatísticas agregadas. Não incluir CSVs nem chaves/secrets.

## IA Insights

O Worker e os passos de configuração estão em `ia-worker/` e `SETUP-IA.md`.
`IA_WORKER_URL` fica vazio enquanto não houver deploy dos secrets no GitHub e
URL pública do Worker.
