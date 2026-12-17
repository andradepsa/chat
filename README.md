# Chat K10

Mensagens, chamadas de voz e vídeo entre pessoas, direto do navegador, sem instalar nada.

## Como entrar

- **Sem login:** abra `Chat Desktop-SEMLOGIN.HTML`.
- **Com conta Google:** abra `Chat Desktop.HTML`. O login serve para a agenda de contatos.
- **Grupos:** abra `ServidorChatK10.html` para manter um servidor de grupos no ar.

Página de entrada: `index.html`.

## Como usar

1. Ao abrir, o chat mostra o seu **ID**. Cada máquina tem um ID próprio.
2. Para conversar, digite o ID da outra pessoa e abra a conversa, ou chame pela agenda.
3. Dá para enviar mensagem de texto, áudio, arquivo e fazer chamada de voz ou vídeo.
4. Em grupo, as mensagens passam pelo servidor de grupos; a chamada de voz/vídeo é direta entre as pessoas.

## Avisos importantes

- Durante uma chamada ou conexão, **permaneça na página do chat**. Sair da aba pode derrubar a conexão.
- Duas páginas do chat na mesma máquina podem disputar o mesmo ID; use uma página por máquina.
- A conexão é direta entre os navegadores. Em rede muito restritiva, empresa ou operadora com NAT fechado, a chamada pode não conectar.
- Não compartilhe seu ID publicamente se não quiser receber contato de desconhecidos.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | Página de entrada com os três caminhos |
| `Chat Desktop-SEMLOGIN.HTML` | Chat sem login |
| `Chat Desktop.HTML` | Chat com login Google e agenda |
| `ServidorChatK10.html` | Servidor de grupos |

---

Projeto de Paulo Sérgio de Andrade.
