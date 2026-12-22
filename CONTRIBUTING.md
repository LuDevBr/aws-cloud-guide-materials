# Como contribuir

Obrigada por querer ajudar! Este repositório acompanha o [AWS Cloud Guide](https://guide.lu.dev.br), e cada material está ligado a uma prática do Guide.

## O que é bem-vindo

- **Issues** para erros: comando que falha, passo desatualizado, link quebrado, texto confuso. Diga o dia, o arquivo, o que você esperava e o que aconteceu (sem colar credenciais, account IDs ou outros dados da sua conta).
- **Pull requests** com correções pontuais em materiais existentes.

## O que não entra por PR

- Novos dias, novos temas ou mudanças na sequência da trilha: abra uma issue para conversar primeiro.
- Materiais que não foram testados.
- Arquivos de terceiros sem licença compatível e atribuição.

## Requisitos de um PR

- Teste o que você alterou e diga como testou (região, sistema operacional, versão da ferramenta).
- Scripts que criam ou removem recursos AWS precisam: região e recursos explícitos, confirmação antes de qualquer remoção, aviso de custo e passos de limpeza.
- Nada de segredos: nada de `.env` reais, chaves, tokens, account IDs, state files do Terraform ou saídas de terminal com dados da sua conta.

Toda contribuição é revisada antes do merge. Ao contribuir, você concorda que seu código fica sob a licença MIT e seus textos e diagramas sob a CC BY 4.0, como o restante do repositório.
