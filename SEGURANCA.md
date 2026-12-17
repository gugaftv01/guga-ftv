# Segurança do site GUGA01FTV

## Área do organizador (modo admin)
- Na primeira tela, toque na aba **🔒 ADMIN** da barra do topo (ou 3 vezes na bola, ou no link terminando em **#admin**) e toque em **Entrar com Google**.
  Não existe mais e-mail e senha no site: só a conta Google do organizador entra.
- Quem abre a área do organizador pelo endereço e não é organizador vê só o botão **Entrar com Google**. Se entrar com outra conta Google,
  aparece **"Esta conta não tem acesso"** e a conta sai na hora.
- Isso é só a tela. **Quem pode gravar de verdade são as regras do banco**: só as duas contas de organizador (UID), e só quando entraram pelo Google.
- O organizador continua logado naquele aparelho até tocar em **Sair**.
- **🔒 Segurança:** mostra as últimas entradas do organizador (data e aparelho) e o histórico antigo de senhas erradas, do tempo do login com senha (pode ser apagado).
- **Saída automática:** depois de 12 horas sem usar o modo organizador, o site pede o login de novo.
- Se o navegador bloquear a janelinha do Google, o site abre o login do Google na página inteira e volta sozinho.

### Configuração no Firebase (projeto `guga-ftv`)
1. **Authentication → Método de login → Google:** ativar.
2. **Authentication → Usuários:** entrar uma vez com a conta Google de cada organizador e conferir o **UID**.
   Se o e-mail da conta Google for o mesmo da conta antiga, o Firebase normalmente junta as duas e o UID continua igual.
   Se o UID mudar, troque o UID nas regras (`database.rules.json`) **e** na lista `ORGANIZADORES` do `index.html`.
3. **Authentication → Configurações → Domínios autorizados:** ter `chaveamento.guga-sites.com.br`.
4. Publicar as regras: **Realtime Database → Regras** (ou `firebase deploy --only database`).
5. **Authentication → Método de login → E-mail/senha:** desativar.

## Banco de dados (Realtime Database, projeto `guga-ftv`)
Regras no arquivo `database.rules.json`:
- `chaveamento`: **todo mundo vê**; **só o organizador logado com Google grava**.
- `bola/position`: aberto como antes (usado por outro site), mas só aceita números `x` e `y` entre -10000 e 10000.
- `tentativas`: histórico antigo de senhas erradas. Ninguém de fora grava mais; só o organizador lê e apaga.
- `online`: cada visitante cria o próprio registro (só com a hora do servidor) e ele some quando a página fecha.
  Como visitante não faz login, o banco não sabe de quem é cada registro: apagar continua aberto (só afeta o contador de pessoas online).
- `acessos`: registro de cada entrada do organizador; só ele grava e lê.
- Qualquer outro caminho: fechado.

As regras antigas eram de "modo de teste": **qualquer pessoa podia apagar ou trocar os resultados**, e elas
**venceriam em 22/12/2026**, quando o site pararia de funcionar. Isso foi corrigido.

Para ter outro organizador: a pessoa entra uma vez com a conta Google dela (vai aparecer "Esta conta não tem acesso"),
copie o **UID** dela em **Authentication → Usuários** e acrescente `|| auth.uid === 'UID'` nas condições das regras
e na lista `ORGANIZADORES` do `index.html`. Publique em **Realtime Database → Regras**.

## Chave do Firebase
A chave só funciona a partir dos endereços do GitHub Pages do site e dos endereços
do próprio Firebase, e só para os serviços usados (Google Cloud → APIs e serviços → Credenciais).
**Se o site for colocado em outro endereço (ex.: Google Sites ou domínio próprio), adicione esse endereço na chave.**

## Backup
Antes das mudanças foi feito um backup completo do banco. Para baixar outro: **Realtime Database → Dados → ⋮ → Exportar JSON**.

## Proteções do site (OWASP Top 10 2025)
- **Regra de segurança (CSP):** o site só carrega código e se conecta aos endereços do Firebase e do login do Google.
- **Impressão digital (SRI):** as bibliotecas do Firebase só rodam se forem exatamente as originais.
- **Sem cópias antigas publicadas:** a pasta `files/` (cópia antiga com a senha velha) foi removida.
