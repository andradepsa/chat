# Portos Seguros — Chat K10

Leia este arquivo antes de alterar o programa. Sempre três portos: o atual aprovado e duas reservas antigas. Mudança primeiro na página de teste; produção só após aprovação do dono. Restaurar é voltar exatamente à versão registrada, sem correção inventada junto. A cada nova versão aprovada em produção, registre como porto atual e tire o mais antigo da lista, mantendo três. Nunca apague o histórico do Git. Versões aprovadas por Paulo Sérgio de Andrade. Quando precisar restaurar, restaura um deles, do mais novo para o mais antigo. Sempre que um novo entrar em produção e estiver tudo correto, escrever o porto seguro.

## Porto Seguro 4 — atual, aprovado em 18/12/2026 

Correções de acessibilidade e segurança da auditoria em produção: contraste do botão principal, dimensões da imagem, títulos dos cartões, área principal e integrity nas tags externas.  - Commit: `9bbc688`

## Porto Seguro 3 — aprovado em 18/12/2026

Sem o título Chat K10 na interface, ID à esquerda e nome à direita no desktop e no celular, telinha do celular com conversas e contatos em outra tela, topo do celular em duas fileiras sem o título, ID à esquerda e nome inteiro na frente, contraste dos contatos no modo escuro corrigido e lixeira na cor padrão dos ícones e texto dos contatos legível ao passar o mouse e servidor recusado não volta sozinho, aviso discreto de mensagem nova e bolinha de não lidas no celular e no computador, sem alterar a interface atual. Aprovado na página de teste e colocado em produção em 18/12/2026.

- Chat com login Google: `Chat Desktop.HTML`
- Chat sem login: `Chat Desktop-SEMLOGIN.HTML`

## Porto Seguro 2 — aprovado em 18/12/2026

Barra única cinza degradê, agenda com barrinha de rolagem, lixeirinha profissional e botão de editar contato, faixa de cada contato até o editar e a lixeira, todos os textos em inglês, tela de login com "← Back to main screen" e "Sign in with Google".

- Commit: `a0c74d9`







## Regra

Mudança nenhuma direto em produção: primeiro na página de teste (`teste/`), Paulo visualiza e aprova, só depois vai para produção, para o usuário final. Todo texto do programa em inglês. Antes de mudar, mostrar o código completo para ele baixar, abrir, conferir e aprovar.

## Servidor — três portos seguros também

### Porto Seguro 1 do servidor — atual, aprovado em 18/12/2026
Servidor com autorização sem exceção: toda pessoa que for se conectar, quem administra o servidor tem que autorizar, senão muita gente conecta e derruba o servidor. Todos os textos da interface em inglês.
- Arquivo: `ServidorChatK10.html`
### Porto Seguro 2 do servidor — reservado
Para a próxima versão aprovada do servidor.
### Porto Seguro 3 do servidor — reservado
Para a seguinte. Sempre três portos seguros do servidor, nunca mais de três.
