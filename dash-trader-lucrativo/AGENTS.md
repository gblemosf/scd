# Trader Lucrativo — instruções do projeto

- O projeto é servido pelo repositório `gblemosf/scd` em
  `https://gabriellemos1.com.br/dash-trader-lucrativo/`.
- `build/config.py` contém a configuração deste funil. `build/build.py` lê as
  planilhas em modo somente leitura, atribui vendas e emite registros crus para
  o navegador calcular as métricas.
- Não alterar planilhas, não publicar CSVs e não incluir PII no HTML. O build
  reduz nome, e-mail e telefone a nome abreviado, e-mail mascarado e UF/país.
- Os custos Meta são multiplicados por 1,1385 quando o toggle de imposto está
  ligado. Vendas são apenas `APPROVED`; `COMPLETED` e a linha de teste de 2017
  ficam de fora.
- Antes de publicar, rode o build, `node --check build/app.js`, o gerador de
  métricas e confirme que não restaram marcadores pendentes nesta pasta.
- Segredos Cloudflare/Anthropic e senha de Insights ficam exclusivamente nos
  GitHub Actions Secrets. Nunca escreva valores secretos nos arquivos.
