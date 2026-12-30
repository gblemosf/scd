# Cron-job.org — atualização a cada 30 minutos

Cadastre uma chamada HTTP `POST` com intervalo de 30 minutos. O token é criado
no GitHub como fine-grained, somente para `gblemosf/scd`, com `Actions: Read and
write`; cole-o apenas no cron-job.org.

**URL**

```text
https://api.github.com/repos/gblemosf/scd/actions/workflows/deploy.yml/dispatches
```

**Método**

```text
POST
```

**Header name**

```text
Accept
```

**Header value**

```text
application/vnd.github+json
```

**Header name**

```text
Authorization
```

**Header value**

```text
Bearer TOKEN_AQUI
```

**Header name**

```text
X-GitHub-Api-Version
```

**Header value**

```text
2022-11-28
```

**Header name**

```text
Content-Type
```

**Header value**

```text
application/json
```

**Body**

```json
{"ref":"main"}
```

Resposta esperada: `204`. `401` indica token ausente/inválido; confira `Bearer `,
espaço final e desative a autenticação HTTP separada do cron-job.org. `403` ou
`404` indica escopo/permissão `Actions: Read and write` insuficiente ou workflow
indisponível na `main`.

URL da dashboard: <https://gabriellemos1.com.br/dash-trader-lucrativo/>.
