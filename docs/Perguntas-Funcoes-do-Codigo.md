# Perguntas sobre as funções do código: E-Scooter GO

Perguntas que a banca pode fazer sobre o código, com uma resposta curta para falar em voz alta e o
arquivo onde está cada função. Estão divididas pelo assunto de cada integrante na apresentação.

> **Como treinar:** um integrante lê a pergunta e o outro responde sem olhar.
> A resposta pode ser com as próprias palavras: o importante é citar **o nome da função** e **o que ela faz**.

---

## Integrante 1: visão geral

**1. Como o código está organizado?**
Em duas pastas: `server/` é o back-end (Node.js) e `public/` é o front-end (as telas). No servidor, cada
arquivo cuida de uma coisa:
- `server.js`: rotas e permissões.
- `database.js`: regras de negócio.
- `conexao.js`: conexão com o banco.
- `inicializacao.js`: cria as tabelas.
- `exportacao.js`: gera a planilha Excel.

**2. Qual é o caminho de uma ação, do clique até o banco?**
A tela chama uma função do `api.js`, que faz um `fetch` para a API. No `server.js`, a rota confere o login
e a permissão e valida os dados. Em seguida chama uma função do `database.js`, que executa o SQL no
PostgreSQL usando o `conexao.js`. A resposta volta em JSON e a tela se redesenha.

**3. Quais bibliotecas vocês usaram no servidor?**
Só quatro:
- `express`: o servidor web e as rotas.
- `pg`: a conexão com o PostgreSQL.
- `cors`: libera chamadas de outra origem.
- `exceljs`: gera a planilha Excel.

O resto, como a criptografia, usa módulos que já vêm no Node.js: `crypto`, `fs`, `path` e `util`.

---

## Integrante 2: locação e funcionalidades

**4. Qual função inicia uma locação?**
No servidor, `iniciarLocacoes()`, em `server/database.js`. Ela recebe os patinetes, o cliente, o telefone, o
tempo, o valor e a forma de pagamento. Na tela, quem chama é `confirmarLocacao()`, em `public/js/patijs.js`.

**5. O que acontece dentro de `iniciarLocacoes()`?**
Tudo roda dentro de uma transação:
1. Trava os patinetes com `SELECT ... FOR UPDATE` e confere se estão com status "livre".
2. Cria o cliente, ou atualiza o cliente existente, identificando pelo telefone (`ON CONFLICT`).
3. Grava a locação.
4. Muda o status do patinete para "locado".

Se algo der errado no meio, nada é gravado.

**6. Como funciona a devolução?**
Pela função `finalizarLocacao()`, em `server/database.js`:
1. Trava o patinete e confere se ele tem uma locação ativa.
2. Busca o valor da multa por minuto nas configurações.
3. Chama `calcularMulta()` e grava a multa.
4. Marca a locação como "finalizada" e devolve o patinete para "livre".

**7. Como a multa é calculada?**
Pela função `calcularMulta()`, em `server/database.js`. A conta é **minutos completos de atraso ×
multa por minuto**. O fim previsto é o início da locação mais o tempo contratado. Se a devolução foi
antes do fim previsto, a multa é zero.

**8. Por que a multa é calculada no servidor e não na tela?**
Porque o navegador pode ser alterado pelo usuário. Se a conta fosse feita na tela, alguém poderia
mudar o valor. Por isso o preço vem da configuração do servidor e a multa é calculada só no back-end.

**9. Como a tela mostra o tempo que falta?**
A função `calcularTempoRestante()`, em `public/js/patijs.js`, faz **início + tempo contratado − agora**.
A função `verificarAtrasos()` avisa quando uma locação passou do tempo. Um `setInterval` repete isso
para o cronômetro andar sozinho.

**10. Como funciona a manutenção?**
`registrarManutencao()` cria o registro e tira o patinete de circulação, com status "manutenção".
`liberarManutencao()` volta o patinete para "livre". As duas ficam em `server/database.js`.

---

## Integrante 3: arquitetura e telas

**11. O que é uma rota e como ela aparece no código?**
Rota é um endereço da API ligado a uma ação. No `server.js` ela é escrita assim:
`app.post("/api/locacoes/iniciar", autenticarRequisicao, somenteOperacao, async (req, res) => {...})`.
Primeiro roda a checagem de login, depois a de permissão, e por último a função que faz o trabalho.

**12. O que é um middleware? Deem um exemplo do código.**
É uma função que roda antes da rota e decide se o pedido continua, chamando `next()`, ou se é barrado.
Exemplos no `server.js`:
- `autenticarRequisicao`: confere o login.
- `somenteAdmin`: confere se é administrador.
- `limitarLogin`: limita as tentativas de login.
- `express.json()`: lê o JSON que veio no pedido.

**13. Como o front-end conversa com o servidor?**
Pela função `apiFetch()`, em `public/js/api.js`. Ela coloca o token no cabeçalho `Authorization: Bearer`
e chama o `fetch`. Se o servidor responder 401 (sessão expirada), ela leva o usuário de volta para o login.

**14. Como a tela mostra as mensagens de erro do servidor?**
A função `lerRespostaOuFalhar()`, em `public/js/api.js`, lê a resposta. Se ela não for de sucesso,
dispara um erro com a mensagem que o servidor mandou. A tela mostra essa mensagem num aviso
(toast) com `exibirAviso()`, de `public/js/common.js`.

**15. Como as telas se atualizam sozinhas?**
Pela função `iniciarAtualizacaoAutomatica()`, em `public/js/common.js`. Ela usa um `setInterval` e
consulta o servidor de tempos em tempos (de 10 a 30 segundos, conforme a tela). A atualização pausa
quando a aba está escondida (`document.hidden`) ou quando o usuário está preenchendo um campo
(`campoEmUsoDentroDe()`), para não atrapalhar.

**16. Como uma página impede o acesso de quem não fez login?**
O arquivo `public/js/auth-guard.js` roda antes da página aparecer. Se não houver token, manda o
usuário para o login. Se a página for só de administrador e o usuário for operador, manda para a tela
de patinetes. A proteção de verdade, porém, é a do servidor: sem token válido, a API não responde.

**17. Como os gráficos e a planilha são gerados?**
Os gráficos usam a biblioteca **Chart.js**, com `new Chart(...)` em `public/js/relatorio.js`.
A planilha é montada pela função `gerarPlanilhaRelatorio()`, em `server/exportacao.js`, que usa o
**ExcelJS** (`new ExcelJS.Workbook()`) e cria as abas Resumo, Locações, Manutenções e Frota.

---

## Integrante 4: banco de dados e segurança

**18. O que faz a função `transacao()`?**
Ela fica em `server/conexao.js`. Abre uma conexão, executa `BEGIN`, roda as operações e faz `COMMIT`.
Se der qualquer erro, faz `ROLLBACK`, ou seja, desfaz tudo. No final, devolve a conexão ao pool com
`release()`. É ela que garante o "tudo ou nada".

**19. O que é o pool de conexões?**
É um grupo de conexões com o banco que ficam abertas e são reaproveitadas. Isso evita abrir uma conexão
nova a cada pedido. Vem da biblioteca `pg` e é criado em `server/conexao.js`.

**20. Como vocês evitam que o mesmo patinete seja alugado duas vezes ao mesmo tempo?**
De duas formas. No código, o `SELECT ... FOR UPDATE` dentro de `iniciarLocacoes()` trava a linha do
patinete: o segundo pedido espera e depois vê que o patinete já está "locado". No banco, um índice
único impede duas locações ativas do mesmo patinete. Num teste com 8 pedidos simultâneos para o mesmo
patinete, 1 foi aceito e 7 foram recusados.

**21. Como a senha é guardada?**
A função `hashSenha()`, em `server/inicializacao.js`, usa **PBKDF2 com SHA-512** e 120 mil repetições.
O `salt` (valor aleatório) é gerado por `gerarSalt()`, com `crypto.randomBytes(16)`. A senha original
nunca é salva, só o hash.

**22. Como o login confere a senha?**
A função `autenticarUsuario()` chama `verificarSenha()`, ambas em `server/database.js`.
`verificarSenha()` calcula o hash da senha digitada e compara com o hash guardado usando
`crypto.timingSafeEqual()`. Essa comparação leva sempre o mesmo tempo, o que não deixa um invasor
descobrir a senha medindo a demora da resposta.

**23. Como funciona o token de login?**
A função `assinarToken()`, em `server/server.js`, junta os dados do usuário (id, nome, nível e validade
de 8 horas) em Base64 e assina com **HMAC-SHA256**, usando uma chave secreta. A cada pedido,
`autenticarRequisicao()` confere a assinatura e a validade. Também consulta o banco para ver se o
usuário continua aprovado e sem bloqueio.

**24. Como funcionam as permissões de administrador e operador?**
A função `permitirNiveis()`, em `server/server.js`, cria os middlewares `somenteAdmin` e
`somenteOperacao`. Se o nível do usuário não estiver na lista, a resposta é **403 (sem permissão)**.
A função `patineteForaDoPonto()` impede o operador de mexer em patinetes de outro ponto.

**25. Como vocês evitam SQL Injection?**
Todas as consultas usam **parâmetros**, como `WHERE id = $1`, com os valores passados à parte. O valor
digitado nunca entra no texto do SQL, então não tem como virar um comando.

**26. E o XSS?**
No front-end, todo texto que aparece na tela passa pela função `escaparHtml()`, em
`public/js/common.js`. Ela troca `<`, `>`, `&` e as aspas por códigos seguros. No servidor,
`validarTexto()` recusa textos com `<` ou `>`.

**27. Como funciona o limite de tentativas de login?**
A função `limitarLogin()`, em `server/server.js`, conta as tentativas por IP num `Map`. Passando de 20
tentativas em 15 minutos, responde **429 (muitas tentativas)**. A função `ipDoCliente()` pega o IP real
do usuário, inclusive quando o acesso vem pelo Cloudflare Tunnel.

**28. Que validações o servidor faz?**
- `validarTexto()`: campo obrigatório, tamanho máximo e sem `<` ou `>`.
- `validarTelefone()`: de 10 a 13 dígitos, com DDD.
- `idOuNulo()`: transforma um ID inválido em `null`, para que nunca encontre um registro errado.

Ficam em `server/server.js` e `server/database.js`.

**29. Por que a exportação em CSV tem um tratamento especial?**
Porque o Excel executa como fórmula um texto que começa com `=`, `+`, `-` ou `@`. A função `csv()`, em
`server/server.js`, coloca um `'` na frente desses valores. Isso se chama prevenção de **CSV Injection**.

**30. Como as tabelas são criadas?**
A função `inicializarBanco()`, em `server/inicializacao.js`, executa o `database.sql` na primeira vez
que o servidor sobe. Os comandos usam `IF NOT EXISTS`, então rodar de novo não estraga nada. No banco
novo, `criarDadosIniciais()` cria o administrador. `migrarDadosLegados()` copia os dados da versão
antiga, que guardava tudo em um único JSON.

---

## Integrante 5: resultados e perguntas gerais

**31. O que acontece se o banco cair?**
A função `traduzirErro()`, em `server/conexao.js`, reconhece o erro de conexão. A função `falhar()`, em
`server/server.js`, responde **503 (serviço indisponível)** com uma mensagem clara. O sistema não inventa
dados nem grava nada pela metade.

**32. Como o servidor desliga sem perder dados?**
A função `encerrar()`, em `server/server.js`, escuta os sinais `SIGINT` e `SIGTERM`. Ela para de aceitar
novos pedidos, espera os que estão em andamento terminarem e fecha o pool do banco. Isso se chama
**graceful shutdown** (encerramento limpo).

**33. Por que `async` e `await` aparecem em quase todas as funções?**
Porque falar com o banco demora. Com `async/await`, o Node.js atende outros usuários enquanto espera a
resposta do banco, sem travar o servidor.

**34. Qual foi a maior dificuldade no código?**
A primeira versão guardava tudo em um único JSON no banco e perdia dados quando duas pessoas usavam o
sistema ao mesmo tempo. Reescrevemos o banco em 9 tabelas, com transações (`transacao()`) e travas por
linha (`FOR UPDATE`). Uma migração automática (`migrarDadosLegados()`) preservou os dados antigos.

**35. O que vocês melhorariam no código?**
- Colocar os testes automatizados no repositório e rodá-los a cada commit (integração contínua).
- Trocar a atualização por tempo (`setInterval`) por WebSockets, para atualizar em tempo real.
- Recuperação de senha e login em dois fatores.

---

## Tabela rápida: função → o que faz

| Função | Arquivo | O que faz |
|---|---|---|
| `iniciarLocacoes()` | server/database.js | Registra a locação com trava e transação |
| `finalizarLocacao()` | server/database.js | Devolve o patinete e grava a multa |
| `calcularMulta()` | server/database.js | Minutos de atraso × multa por minuto |
| `registrarManutencao()` / `liberarManutencao()` | server/database.js | Tira e devolve o patinete à frota |
| `autenticarUsuario()` / `verificarSenha()` | server/database.js | Confere usuário e senha |
| `hashSenha()` / `gerarSalt()` | server/inicializacao.js, database.js | Senha com PBKDF2 + salt |
| `transacao()` | server/conexao.js | BEGIN, COMMIT ou ROLLBACK |
| `consultar()` | server/conexao.js | Executa uma consulta simples |
| `traduzirErro()` | server/conexao.js | Transforma erro do banco em resposta clara |
| `assinarToken()` | server/server.js | Cria o token de login (HMAC, 8 h) |
| `autenticarRequisicao()` | server/server.js | Confere o token a cada pedido |
| `permitirNiveis()` | server/server.js | Permissão por perfil (admin/operador) |
| `limitarLogin()` | server/server.js | 20 tentativas a cada 15 min |
| `validarTexto()` / `validarTelefone()` | server/server.js | Valida os dados recebidos |
| `csv()` | server/server.js | Evita fórmulas maliciosas no CSV |
| `encerrar()` | server/server.js | Desliga o servidor sem perder dados |
| `inicializarBanco()` | server/inicializacao.js | Cria as tabelas na primeira execução |
| `gerarPlanilhaRelatorio()` | server/exportacao.js | Monta a planilha Excel |
| `apiFetch()` | public/js/api.js | Chama a API levando o token |
| `lerRespostaOuFalhar()` | public/js/api.js | Mostra o erro que o servidor mandou |
| `escaparHtml()` | public/js/common.js | Protege as telas contra XSS |
| `iniciarAtualizacaoAutomatica()` | public/js/common.js | Atualiza as telas sozinho |
| `confirmarLocacao()` | public/js/patijs.js | Envia a locação a partir da tela |
| `calcularTempoRestante()` | public/js/patijs.js | Cronômetro da locação |
| `render()` | public/js/patijs.js | Desenha os cards dos patinetes |
