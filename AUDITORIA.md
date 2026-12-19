# Auditoria do Chat K10

Este arquivo registra as auditorias de software do Chat K10. A cada auditoria nova, adicione uma entrada datada, sem apagar as antigas. Auditoria só verifica, nunca altera o repositório. Correção só com aval do dono, primeiro na página de teste.

## 17 e 18/12/2026 — bancada local anterior

Antes da auditoria online, já havia sido feita uma bancada local registrada com ESLint, Semgrep, TypeScript, CodeQL, Sonar, Playwright, OSV, Lighthouse e axe: 0 erros nas verificações principais, bibliotecas limpas no OSV e CodeQL só com trechos de código morto, que o dono mandou não mexer, porque código funcionando não se toca só para limpar aviso. Correções já feitas antes desta auditoria: reconexão automática aos contatos salvos, duração do áudio, banner de chamada, chamada ao servidor barrada com aviso e rate-limit do servidor sem contar chunks; e o refinamento dos dois chats com simultaneidade conexão/chamada, aviso de recusa, presença, troca de ID em colisão sem login, transferência rejeitada, teto de chunk, nome do grupo e agenda Google. Primeira bancada, reexecutada na noite de 17/12/2026 nos dois chats já com as correções do dia: ESLint 0 erros, Semgrep 0 achados, TypeScript 0 erros, CodeQL 6 achados de código morto, Sonar só estilo/complexidade sem segurança nova. Segunda bancada, 17/12/2026 à noite, ferramentas gratuitas e locais: Playwright carregou as 3 páginas com 0 erros, bibliotecas sem vulnerabilidade conhecida no OSV, Lighthouse e axe com contraste de botões apontado, OWASP ZAP não rodou por não estar instalado, recomendações pendentes de decisão registradas. Bancada única do servidor em 18/12/2026: ESLint/Semgrep/TypeScript/Playwright 0 erros, bibliotecas 0 vulnerabilidades conhecidas, Sonar 39 apontamentos de estilo/falso alarme, axe contraste sério em 3 nós, CodeQL e ZAP não rodaram, SRI ausente ficou opcional então.

## 18/12/2026 — auditoria online

- Alvo: https://andradepsa.github.io/chat e repositório andradepsa/chat.
- Regra: só serviço online, gratuito e bom de verdade, sem instalar programa e sem plano pago.
- Bateria pública: PageSpeed, WAVE, Observatory, SecurityHeaders, SSL Labs, Internet.nl, ImmuniWeb, Sucuri, W3C HTML/CSS/links, Rich Results/Schema.
- Serviços com cadastro: GitHub CodeQL/Dependabot/Secret Scanning, SonarQube Cloud, Semgrep, Codacy, Snyk, DeepSource, Socket, WebPageTest. Renovate excluído pelo dono por alterar o repositório.
- Resultado: nenhum erro grave.
- Correções consolidadas (cinco): contraste do botão principal, imagem sem tamanho declarado, ordem de títulos, ausência de área principal e trava de integridade SRI nas tags externas. Cabeçalhos de segurança ficaram como limitação do GitHub Pages.
- As correções foram feitas primeiro na página de teste, com cópia de segurança, aprovadas pelo dono e depois subidas para produção em index.html e ServidorChatK10.html. Ressalva honesta: as quatro tags do Firebase ficam nas páginas do Chat e ainda não receberam a trava em produção.
- Porto seguro registrado no PORTO-SEGURO.md, mantendo sempre três versões.

## 18/12/2026 — decisão do dono: sem trava de integridade no código

- O dono decidiu que não tem que ter trava de integridade (SRI) no código, porque ele atualiza direto; a trava foi removida de `teste/ServidorChatK10.html` (5 tags) e de `ServidorChatK10.html` da produção (1 tag), removendo somente os atributos `integrity` e `crossorigin` adicionados nesta correção, sem tocar em nenhuma outra linha e sem trocar versão.
- Nas páginas do Chat em teste nenhuma trava chegou a ser confirmada nesta etapa, portanto não houve o que remover nelas.
- As demais correções aprovadas (contraste do botão, tamanho da imagem, ordem de títulos e área principal) permanecem como estão.

## 18/12/2026 — teste de produção autorizado pelo dono

- Subida para produção autorizada pelo dono como **teste de produção**, para provar no programa instalado se abre direto já logado; ainda **não é versão final aprovada**.
- Correções subidas, já testadas antes na página de teste: entrada só pula direto no aplicativo instalado (página comum fica na apresentação), escolha guardada em `localStorage` + cookie de 1 ano, e sessão/perfil do Google com reserva em cookie de longa duração, reposição ao abrir e logout expirando o cookie, sem token em cookie.
- Visual da página de apresentação não foi alterado.

## 18/12/2026 — versão aprovada como produção

- O dono testou no aparelho dele e confirmou: o aplicativo instalado carrega direto no aplicativo, não puxa mais a página inicial; pelo site comum fica na apresentação; recarregar dentro do aplicativo continua no aplicativo.
- Com isso, sai a palavra teste: esta versão fica **aprovada como produção**, a terceira versão de produção aprovada.
- Registrada como porto atual no `PORTO-SEGURO.md`, mantendo exatamente três portos seguros.

## 18/12/2026 — teste de produção: ícone de carregando na entrada

- Subida para produção autorizada pelo dono como **teste de produção**, ainda **não é versão final aprovada**. A produção anterior já está aprovada, não está mais como teste.
- Mesmo programinha feito antes na página de teste: na entrada, só um ícone de carregando simples por três segundos enquanto confere escolha guardada e aplicativo instalado; se for pular, pula sem mostrar a apresentação; se não for pular, mostra a apresentação depois. Visual intacto.
- Portos seguros não foram alterados nesta subida.

## 18/12/2026 — produção para valer: ícone de carregando aprovado

- O dono aprovou e mandou colocar na produção para valer: sai a palavra teste e esta versão fica **aprovada como produção**.
- Registrada como porto atual aprovado no `PORTO-SEGURO.md`, mantendo exatamente três portos seguros.
