# InRepoForge

Nesta pasta ficam, quando houver, dois arquivos, cada um só com o JWS compacto:

| Arquivo | Tipo (`typ`) | Para quê |
|---|---|---|
| `aviso-contingencia.jws` | `aviso_contingencia` | Avisa que o serviço de licenças está fora, para a factory valer pela contingência |
| `revogacao-chave.jws` | `revogacao_chave` | Revoga uma chave de assinatura; a maior `sequencia` vence, sem volta |

Hoje não há aviso nem revogação.
