# Portos Seguros — Chat K10

Versões aprovadas por Paulo Sérgio de Andrade. Sempre três portos seguros, nunca mais de três. Quando precisar restaurar, restaura um deles, do mais novo para o mais antigo. Sempre que um novo entrar em produção e estiver tudo correto, escrever o porto seguro.

## Porto Seguro 3 — atual, aprovado em 18/12/2026

Barra única cinza degradê, agenda com barrinha de rolagem, lixeirinha profissional e botão de editar contato, faixa de cada contato até o editar e a lixeira, todos os textos em inglês. Aprovado na página de teste e colocado em produção em 18/12/2026.

- Chat com login Google: `Chat Desktop.HTML`
- Chat sem login: `Chat Desktop-SEMLOGIN.HTML`
- Commit: `a0c74d9` — "Chat K10: agenda rolagem editar contato e textos em ingles aprovados"

## Porto Seguro 2 — aprovado em 18/12/2026

Modelo novo, barra única com tudo numa linha só, cada item separado com plano de fundo em cinza degradê, sem a escrita "servidor: online" e sem "aba própria".

- Commit: `d253950` — "Chat K10: barra unica cinza em degrade aprovada pelo Paulo"

## Porto Seguro 1 — aprovado em 18/12/2026 às 09:39

Dimensionamento equilibrado, topo compacto e área de conversa grande, painéis preenchendo a tela, botãozinho discreto de atualizar, bolinha verde/amarela Google.

- Commit: `7e5cf3d` — "Chat K10: balanced sizing, compact top and bigger conversation"

## Regra

Mudança nenhuma direto em produção: primeiro na página de teste (`teste/`), Paulo visualiza e aprova, só depois vai para produção, para o usuário final. Todo texto do programa em inglês. Antes de mudar, mostrar o código completo para ele baixar, abrir, conferir e aprovar.

Correção do botão de voltar (18/12/2026): a tela de login tem "← Back to main screen" e "Sign in with Google" em inglês. Vale para os três portos seguros: se restaurar o Porto 1 ou o Porto 2, aplicar essa correção do botão junto, para ficar tudo corretinho e não dar problema. Só esse botão.

## Servidor — três portos seguros também

### Porto Seguro 1 do servidor — atual, aprovado em 18/12/2026
Servidor com todos os textos da interface em inglês, internacional. Aprovado e colocado em produção em 18/12/2026.
- Arquivo: `ServidorChatK10.html`
### Porto Seguro 2 do servidor — reservado
Para a próxima versão aprovada do servidor.
### Porto Seguro 3 do servidor — reservado
Para a seguinte. Sempre três portos seguros do servidor, nunca mais de três.
