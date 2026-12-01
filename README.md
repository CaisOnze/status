# Status da Cais Onze

Os arquivos públicos de status dos serviços da Cais Onze, servidos pelo GitHub Pages, com uma pasta por produto.

- `inrepoforge/`: o aviso de contingência e a revogação de chave do serviço de licenças da InRepoForge, quando houver.

Cada arquivo `.jws` é um JWS compacto, assinado com RS256. A factory confere a assinatura com as chaves públicas que traz e recusa um tipo no lugar do outro. Um arquivo sem assinatura válida não vale nada.
