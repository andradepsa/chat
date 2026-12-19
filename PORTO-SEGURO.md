# Portos Seguros — Chat K10

Leia este arquivo antes de alterar o programa. Sempre três portos: o atual aprovado e duas reservas antigas. Mudança primeiro na página de teste; produção só após aprovação do dono. Restaurar é voltar exatamente à versão registrada, sem correção inventada junto. A cada nova versão aprovada em produção, registre como porto atual e tire o mais antigo da lista, mantendo três. Nunca apague o histórico do Git. Versões aprovadas por Paulo Sérgio de Andrade. Quando precisar restaurar, restaura um deles, do mais novo para o mais antigo. Sempre que um novo entrar em produção e estiver tudo correto, escrever o porto seguro.

## Porto Seguro 6 — atual, aprovado em 18/12/2026

Produção para valer aprovada pelo dono: entrada com só um ícone de carregando por três segundos enquanto confere escolha guardada e aplicativo instalado, sem piscar a tela do site antes de pular para o aplicativo; se não for pular, mostra a apresentação depois. Visual intacto.

- Commit: `fa7c4eb`

## Porto Seguro 5 — reserva, aprovado em 18/12/2026

Entrada e sessão aprovadas em produção pelo dono: aplicativo instalado carrega direto no aplicativo já logado, site comum fica na apresentação, recarregar dentro do aplicativo continua no aplicativo. Escolha e sessão guardadas em localStorage + cookie de longa duração, sem token em cookie.

- Commit: `7a7d8bb`

## Porto Seguro 4 — reserva, aprovado em 18/12/2026

Correções de acessibilidade e segurança da auditoria em produção: contraste do botão principal, dimensões da imagem, títulos dos cartões, área principal e integrity nas tags externas.

- Commit: `9bbc688`

## Regra

Mudança nenhuma direto em produção: primeiro na página de teste (`teste/`), Paulo visualiza e aprova, depois sobe. A cada versão nova aprovada em produção, registrar aqui como porto atual e tirar o mais antigo da lista, mantendo exatamente três portos seguros no total. Sem apagar o histórico do Git.

## Servidor — três portos seguros também

### Porto Seguro 1 do servidor — atual, aprovado em 18/12/2026

Servidor com autorização sem exceção: toda pessoa que for se conectar, quem administra o servidor tem que autorizar, mesmo se já conectou antes e mesmo se já foi autorizada antes. Depois que autorizar, a pessoa conecta. Se o servidor desligar e ligar de novo, todos precisam ser autorizados novamente. É só isso e nada mais.

- Arquivo: `ServidorChatK10.html`

### Porto Seguro 2 do servidor — reservado

Para a próxima versão aprovada do servidor.

### Porto Seguro 3 do servidor — reservado

Para a seguinte. Sempre três portos seguros do servidor, nunca mais de três.
