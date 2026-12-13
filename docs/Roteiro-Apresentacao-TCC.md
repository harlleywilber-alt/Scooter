# Roteiro da apresentação do TCC: E-Scooter GO

**Tempo total: 15 minutos**, com slides e o sistema funcionando ao vivo.

| Tempo | Quem | Parte |
|---|---|---|
| 0:00 – 1:30 | Integrante 1 | Slide 1: abertura, problema e objetivo |
| 1:30 – 3:00 | Integrante 2 | Slide 2: o que o sistema faz |
| 3:00 – 4:30 | Integrante 3 | Slide 3: como foi construído |
| 4:30 – 6:00 | Integrante 4 | Slide 4: dados confiáveis e seguros |
| 6:00 – 8:00 | Integrante 2 | **Demonstração 1:** operador faz uma locação |
| 8:00 – 10:00 | Integrante 3 | **Demonstração 2:** devolução com multa e manutenção |
| 10:00 – 12:00 | Integrante 4 | **Demonstração 3:** painel do administrador e relatórios |
| 12:00 – 13:30 | Integrante 5 | Slide 5: resultados, conclusão e perguntas |
| 13:30 – 15:00 | — | **Folga** para imprevistos (internet, login, tela lenta) |

> Cada fala de slide tem cerca de 190 palavras, o que dá 1min30 em ritmo calmo.
> O Integrante 5 também fica no computador durante a demonstração, clicando enquanto os outros falam.
> Assim todos aparecem e ninguém precisa falar e operar ao mesmo tempo.

---

## Preparação antes de entrar na sala (obrigatória)

1. Ligar o Docker, o banco e o servidor (`INICIAR SITE.bat`) e abrir o sistema no navegador.
   Testar o login de **administrador** e de **operador** antes de entrar.
2. Deixar duas abas abertas: uma logada como **operador** (tela de patinetes) e outra como **administrador**.
3. **Para mostrar a multa:** cerca de 20 minutos antes de começar, iniciar uma locação de **15 min** pelo
   operador. Na hora da demonstração ela já estará **atrasada**, e a devolução vai mostrar a multa calculada.
4. Ter um cadastro de operador **pendente** para aprovar ao vivo (criar pela tela de login, em "Cadastrar").
5. Deixar o PowerPoint aberto em outra janela e ensaiar a troca **slides → navegador → slides** (Alt+Tab).
6. Plano B: se o sistema falhar, tirar prints das telas antes e colocá-los numa pasta para mostrar.

---

## Integrante 1: Slide 1, abertura (0:00 – 1:30)

> Boa tarde a todos. Nós somos [nomes] e vamos apresentar o **E-Scooter GO**, um sistema web de gestão
> de **locação recreativa** de patinetes elétricos.
>
> Funciona assim: o cliente vai até um ponto de retirada, escolhe por quanto tempo quer andar, paga e
> sai com o patinete. Quando o tempo acaba, ele devolve o patinete **no mesmo ponto**. Por trás disso
> existe uma operação que precisa ser controlada: qual patinete está livre, quem alugou, por quanto
> tempo, se devolveu atrasado, quanto deve pagar de multa e quais patinetes estão em manutenção.
>
> **O problema** é que muitas empresas pequenas ainda fazem esse controle em planilhas e anotações.
> Isso gera perda de informação, erros no cálculo da cobrança e até o mesmo patinete alugado para
> duas pessoas ao mesmo tempo.
>
> **Nosso objetivo** foi centralizar toda essa operação em uma única plataforma web, segura, em que as
> regras de negócio ficam no servidor, ou seja, não dependem do navegador do usuário, e que gera
> automaticamente os relatórios financeiros da empresa.
>
> Agora o [Integrante 2] vai mostrar o que o sistema faz.

---

## Integrante 2: Slide 2, o que o sistema faz (1:30 – 3:00)

> O sistema tem dois perfis de usuário. O **administrador** tem acesso total: cadastra a frota e os
> pontos de retirada, aprova ou bloqueia usuários, define os preços e acompanha os relatórios.
> Já o **operador** trabalha em um único ponto: ele só vê os patinetes daquele ponto, inicia e finaliza
> as locações e registra manutenções. Esse controle de acesso por perfil se chama **RBAC**.
>
> Nas funcionalidades, temos o controle da **frota**: cada patinete aparece como disponível, alugado
> ou em manutenção. Na **locação**, o cliente escolhe o tempo, e um cronômetro mostra quanto falta.
> Quando o tempo acaba, ele devolve o patinete no mesmo ponto. Se passar do tempo, a **multa por
> atraso** é calculada automaticamente pelo servidor, por minuto de atraso. Temos o registro de **manutenções** com
> prioridade e custo, os **pontos de retirada** e os **relatórios** de faturamento, gastos e lucro,
> que podem ser exportados em Excel, CSV ou PDF.
>
> Daqui a pouco vamos mostrar tudo isso funcionando. Antes, o [Integrante 3] explica como o sistema
> foi construído.

---

## Integrante 3: Slide 3, como foi construído (3:00 – 4:30)

> O E-Scooter GO segue uma **arquitetura em três camadas**, no modelo cliente-servidor.
>
> A primeira camada é o **front-end**: as telas que rodam no navegador, feitas em HTML, CSS e
> JavaScript puro. Funcionam no computador e no celular.
>
> O front-end conversa por HTTP, trocando dados em JSON, com a segunda camada, o **back-end**. Ele
> foi feito em **Node.js com Express** e oferece uma **API REST** com 37 rotas. É no back-end que ficam o
> login, as permissões e todas as regras de negócio.
>
> A terceira camada é o **banco de dados PostgreSQL**, que roda dentro de um container **Docker**.
> Assim o banco funciona igual em qualquer computador.
>
> Algumas decisões importantes: o servidor é **sem estado**, ou seja, cada pedido leva um token que
> identifica o usuário. As telas se **atualizam sozinhas** a cada poucos segundos. E o relatório
> é gerado como uma **planilha Excel real**, com a biblioteca ExcelJS.
>
> O [Integrante 4] vai falar agora de como protegemos os dados.

---

## Integrante 4: Slide 4, dados confiáveis e seguros (4:30 – 6:00)

> Os dados ficam em um **banco relacional com 9 tabelas**, como patinetes, locações, clientes e
> manutenções, ligadas por **chaves estrangeiras** e com restrições que impedem valores inválidos.
>
> Toda operação importante usa **transações**: ou tudo é gravado, ou nada é. Para evitar que duas
> pessoas aluguem o mesmo patinete ao mesmo tempo, o banco **trava a linha** daquele patinete durante
> a locação. Testamos isso com 8 pedidos simultâneos para o mesmo patinete: **1 foi aceito e os outros
> 7 foram recusados**, como esperado.
>
> Na segurança, as senhas são guardadas com **hash PBKDF2 e salt**, então nem nós conseguimos ver a
> senha original. O login gera um **token assinado** que vale 8 horas. Bloqueamos **SQL Injection**
> com consultas parametrizadas e **XSS** com escape de HTML. Há um **limite de tentativas de login**,
> 20 a cada 15 minutos, e uma **auditoria** que registra quem fez o quê e quando.
>
> Agora vamos ver o sistema funcionando.

*(Trocar para o navegador. O Integrante 5 assume o mouse.)*

---

## Demonstração ao vivo (6:00 – 12:00)

### Integrante 2: Demo 1, operador faz uma locação (6:00 – 8:00)

O que mostrar, na aba do **operador**:
1. A tela de patinetes: os cards com o status de cada patinete (disponível, alugado, em manutenção) e os filtros.
2. Iniciar uma locação: escolher um patinete livre, preencher nome e telefone do cliente,
   tempo e forma de pagamento, e confirmar.
3. O aviso verde de sucesso e o **cronômetro** começando no card.

> Aqui estamos logados como operador. Ele vê só os patinetes do ponto dele. Vou alugar este patinete:
> preencho o cliente, escolho o tempo e o pagamento. O preço vem da configuração do servidor, não do
> navegador. Pronto: a locação foi registrada e o cronômetro já está rodando.

### Integrante 3: Demo 2, devolução com multa e manutenção (8:00 – 10:00)

O que mostrar, ainda como **operador**:
1. A locação preparada antes, já **atrasada** (destacada no card).
2. Finalizar a devolução e mostrar a **multa** calculada (minutos de atraso × multa por minuto).
3. Registrar uma **manutenção** em um patinete (problema e prioridade) e mostrar que ele sai da
   lista de disponíveis.

> Esta locação começou antes da apresentação e já passou do tempo. Ao devolver, o servidor calcula
> a multa sozinho: minutos completos de atraso vezes o valor por minuto. Agora vou mandar este outro
> patinete para manutenção. Ele fica indisponível até o administrador liberar.

### Integrante 4: Demo 3, administrador e relatórios (10:00 – 12:00)

O que mostrar, na aba do **administrador**:
1. O painel admin: **aprovar** o cadastro de operador que estava pendente.
2. A tela de **relatórios**: os cards de faturamento, gastos e lucro, e os gráficos.
   A locação feita há pouco já aparece.
3. **Exportar** o relatório em Excel e abrir a planilha com as abas.

> Agora como administrador. Aqui estão os cadastros pendentes: vou aprovar este operador. Nos
> relatórios vemos faturamento, gastos e lucro do mês, com gráficos. A locação que fizemos agora
> já entrou. E posso exportar tudo em uma planilha Excel, com resumo, locações, manutenções e frota.

*(Voltar para o PowerPoint, slide 5.)*

---

## Integrante 5: Slide 5, resultados e conclusão (12:00 – 13:30)

> Como resultado, o E-Scooter GO entrega quatro ganhos para a empresa. Primeiro, **tudo em um só
> lugar**: frota, locações, manutenções e relatórios no mesmo sistema. Segundo, **sem locação dupla**:
> um patinete só pode estar com um cliente por vez. Terceiro, **cobrança correta**: o preço e a multa
> são calculados pelo servidor, sem conta manual. E quarto, **dados protegidos**, com senhas
> criptografadas e acesso de acordo com o perfil de cada usuário.
>
> **Concluímos** que o sistema cumpre o objetivo proposto: troca as planilhas e anotações por um
> sistema único, confiável e fácil de usar, pronto para a rotina de uma empresa de locação recreativa.
>
> Como **próximos passos**, queremos incluir os testes no repositório com integração contínua, usar
> WebSockets para atualização em tempo real, oferecer recuperação de senha e login em dois fatores e
> publicar o sistema com domínio próprio e HTTPS.
>
> Agradecemos a atenção da banca. Ficamos à disposição para perguntas.

---

## Dicas para cumprir o tempo

- **Ensaiem com cronômetro** pelo menos duas vezes, com a demonstração completa.
- Se a demonstração atrasar, cortem primeiro a **manutenção** (Demo 2, passo 3) e depois a
  **exportação em Excel** (Demo 3, passo 3).
- Não leiam o slide: o slide tem só os tópicos e a fala explica.
- Quem não está falando fica de olho no tempo e faz um sinal discreto com 30 segundos restantes.
- Para as perguntas da banca, estudem o capítulo 15 da `Documentacao-Tecnica-E-Scooter-GO.pdf`.
