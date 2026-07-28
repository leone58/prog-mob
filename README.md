# 📘 Roteiro da Aula — Armazenamento de Dados em Aplicações Móveis

> **Para o professor:** este arquivo é o seu "colinha". Ele traz, quase palavra por palavra,
> o que você pode **falar** e o que pode **perguntar** aos alunos. Fale com calma, no seu ritmo.
> Não precisa decorar — pode ler daqui mesmo. O site aberto na tela vai te ajudar a mostrar tudo.
>
> ⏱️ **Duração total: 150 minutos** (Semana 8 + Semana 9).
>
> 💡 **Dica de ouro:** sempre que tiver um exemplo de código no site, **clique em "Executar"** na frente
> dos alunos. Ver a coisa acontecer prende muito mais a atenção do que só explicar.

---

## 🗺️ Como usar este roteiro

- Cada bloco tem: **[O QUE FALAR]** (o texto que você fala) e **[PERGUNTAR]** (perguntas para os alunos).
- Os tempos são uma sugestão. Se estiver rendendo, siga em frente; se travar, respira e repete com outras palavras.
- Onde estiver escrito 👉 **MOSTRE NA TELA**, é hora de apontar para a seção correspondente do site.

---

## ⏱️ 0–5 min — Abertura e boas-vindas

**[O QUE FALAR]**
> "Bom dia, pessoal! Tudo bem com vocês? Hoje a nossa aula é sobre uma coisa que TODO aplicativo do celular
> de vocês faz o tempo todo, mesmo que a gente nem perceba: **guardar informações**.
> Pensa comigo: quando você fecha o Instagram e abre de novo, suas fotos continuam lá, né?
> Quando você fecha o WhatsApp, as conversas não somem. Como será que isso acontece? É exatamente isso
> que a gente vai descobrir hoje."

**[PERGUNTAR]**
> - "Alguém consegue me dizer um app que vocês usam todo dia?"
> - "E o que será que esse app precisa 'lembrar' de vocês?"

👉 **MOSTRE NA TELA:** a página inicial (Início) e a **Agenda de hoje**. Leia a agenda rapidinho para eles saberem o caminho.

---

## 📗 SEMANA 8 — Introdução ao Armazenamento de Dados (≈ 45 min)

### ⏱️ 5–18 min — Aula 1: Conceitos básicos

👉 **MOSTRE NA TELA:** seção **Semana 8 → Aula 1**.

**[O QUE FALAR]**
> "Vamos começar do começo. **Dado** é qualquer informação que o app precisa lembrar: o seu nome,
> a sua senha, as suas fotos, os itens do carrinho de uma loja. Se o app não guardasse isso em algum lugar,
> toda vez que você fechasse, ele te trataria como um estranho de novo."
>
> "E existem dois tipos de memória. A **memória temporária** é aquela que some quando o app fecha —
> é tipo você decorar um número de telefone de cabeça: daqui a pouco esquece. Já o **armazenamento permanente**
> é como anotar o número num caderno: fica salvo pra sempre, mesmo que você feche tudo."
>
> "E tem mais um detalhe: os dados podem ficar **no próprio aparelho** (a gente chama de *local*) ou
> **na internet, num servidor** (a gente chama de *nuvem*). Guarda essas duas palavrinhas: **local** e **nuvem**."

**[PERGUNTAR]**
> - "Me dá um exemplo de algo que precisa ficar salvo pra sempre num app?"
> - "Se eu troco de celular e minhas conversas do WhatsApp aparecem no aparelho novo, esses dados estavam salvos onde: local ou na nuvem?" *(resposta: na nuvem)*

> 🗣️ **Se alguém não entender:** use a analogia do **caderno** que está no site (memória de cabeça x anotar no caderno).

---

### ⏱️ 18–28 min — Aula 2: Ferramentas de armazenamento

👉 **MOSTRE NA TELA:** **Semana 8 → Aula 2** (a tabela de ferramentas).

**[O QUE FALAR]**
> "Beleza, mas ONDE a gente guarda esses dados? Existem várias 'ferramentas'. Vou mostrar as principais
> nesta tabela aqui na tela."
>
> "A mais simples é o **chave-valor**: imagina uma etiqueta com um valor. Por exemplo, a etiqueta 'tema'
> guarda o valor 'escuro'. Serve pra coisas pequenas, tipo preferências do usuário."
>
> "Depois temos os **arquivos**, pra guardar fotos, documentos. Temos o **banco de dados**, que é o queridinho
> quando temos MUITOS dados organizados — como uma lista enorme de contatos. E temos o **banco na nuvem**,
> pra quando os dados precisam ser compartilhados entre vários aparelhos, tipo as mensagens de um chat."

**[PERGUNTAR]**
> - "Se eu quero guardar apenas se o modo escuro está ligado ou desligado, qual ferramenta é a mais simples?" *(chave-valor)*
> - "E pra guardar uma lista com 5.000 produtos de uma loja?" *(banco de dados)*

> 💬 **Observação para falar:** "Aqui no navegador existe o `localStorage`, que funciona igual a esse chave-valor.
> Daqui a pouco a gente vai usar ele de verdade num console. Segura essa curiosidade!"

---

### ⏱️ 28–38 min — Aula 3: Estrutura de banco de dados

👉 **MOSTRE NA TELA:** **Semana 8 → Aula 3** (a tabela `usuarios`).

**[O QUE FALAR]**
> "Agora presta atenção nesta tabela na tela, porque isso é o **coração** de tudo. Um banco de dados guarda
> as informações em **tabelas**, que são muito parecidas com uma planilha do Excel."
>
> "Repara: as **colunas** são os campos — aqui temos `id`, `nome`, `email` e `idade`. E cada **linha**
> é um registro completo, ou seja, uma pessoa inteira. Essa linha da Ana é um registro; a do Bruno é outro."
>
> "E tem uma coluna especial: o `id`. Ele é o que a gente chama de **chave primária**. É um número único
> que nunca se repete e serve pra identificar cada pessoa sem confusão — igual o número da matrícula de vocês
> aqui na escola. Pode existir duas Anas, mas o `id` de cada uma é diferente."

**[PERGUNTAR]**
> - "Quantas colunas essa tabela tem? E quantos registros (linhas)?" *(4 colunas, 3 registros)*
> - "Por que a gente não pode usar o 'nome' como identificador único no lugar do id?" *(porque pode existir gente com o mesmo nome)*

---

### ⏱️ 38–45 min — Aula 4: Boas práticas

👉 **MOSTRE NA TELA:** **Semana 8 → Aula 4** (os cartões "Faça" e "Evite").

**[O QUE FALAR]**
> "Pra fechar a Semana 8, umas dicas de ouro de quem trabalha com dados de verdade. Do lado verde, o que a gente DEVE fazer:
> guardar só o que precisa, checar se o dado faz sentido antes de salvar (por exemplo, um email tem que ter arroba),
> e proteger dados sensíveis — **senha a gente NUNCA guarda em texto puro**, sempre embaralhada."
>
> "Do lado vermelho, o que a gente EVITA: guardar informação que não usa, deixar campos sem tipo definido,
> e repetir a mesma informação em vários lugares, porque aí uma hora elas ficam diferentes e vira bagunça."

**[PERGUNTAR]**
> - "Por que vocês acham que é perigoso guardar a senha visível, em texto puro?"
> - "Se um site guarda seu email, ele deveria também guardar seu histórico de navegação sem necessidade? Por quê?"

---

## ☕ ⏱️ 45–55 min — Pausa e dúvidas

**[O QUE FALAR]**
> "Vamos fazer uma pausa rápida de uns minutinhos. Aproveitem pra me perguntar qualquer coisa da Semana 8 —
> não tem pergunta boba. Quando voltarmos, a gente vai colocar a mão na massa de verdade."

---

## 📙 SEMANA 9 — Implementação de Banco de Dados (≈ 65 min)

### ⏱️ 55–65 min — Aula 1: Configuração do ambiente

👉 **MOSTRE NA TELA:** **Semana 9 → Aula 1**. Aqui tem o **primeiro console**!

**[O QUE FALAR]**
> "Agora vamos falar de como um programador se prepara ANTES de criar o banco de dados. É como arrumar
> a cozinha antes de cozinhar: você separa os ingredientes e as panelas primeiro. No mundo da programação,
> a gente instala o editor de código, a plataforma do app e a biblioteca do banco de dados. Depois faz um
> teste rápido pra ver se está tudo funcionando."

👉 **AÇÃO:** clique no botão **▶ Executar** do console. Mostre a saída aparecendo.

**[O QUE FALAR ao executar]**
> "Olha só! Eu cliquei em executar e o computador respondeu 'Ambiente configurado com sucesso' e até fez
> uma continha, 2 + 2 = 4. Isso é o famoso teste do 'Olá, mundo': se apareceu, é sinal de que está tudo pronto."

**[PERGUNTAR]**
> - "Por que será que a gente testa com um exemplo bobinho antes de fazer o programa de verdade?"

---

### ⏱️ 65–78 min — Aula 2: Criação de banco de dados

👉 **MOSTRE NA TELA:** **Semana 9 → Aula 2** (console SQL com `CREATE TABLE`).

**[O QUE FALAR]**
> "Pra conversar com o banco de dados, a gente usa uma linguagem chamada **SQL**. Não se assustem com o nome,
> ela é bem parecida com inglês. Pra criar uma tabela, usamos o comando `CREATE TABLE`, que significa
> literalmente 'criar tabela'."
>
> "Repara no código: eu dou um nome pra tabela (`usuarios`) e depois listo as colunas, dizendo o **tipo** de
> cada uma. `TEXT` é texto, `INTEGER` é número inteiro. Aquele `PRIMARY KEY` no `id` marca ele como a chave
> primária, e o `NOT NULL` no nome significa 'esse campo é obrigatório, não pode ficar vazio'."

👉 **AÇÃO:** clique em **▶ Executar** e mostre a mensagem de "tabela criada".

**[PERGUNTAR]**
> - "O que vocês acham que `INTEGER` guarda: texto ou número?"
> - "Se eu marquei o nome como NOT NULL, posso cadastrar um usuário sem nome?" *(não)*

---

### ⏱️ 78–98 min — Aula 3: Operações CRUD (a estrela da aula!)

👉 **MOSTRE NA TELA:** **Semana 9 → Aula 3** (a legenda do CRUD e o console de INSERT/SELECT).

**[O QUE FALAR]**
> "Chegamos na parte mais importante de toda a aula. Escrevam essa palavra aí: **CRUD**. São as 4 coisas
> que a gente faz com qualquer dado, em qualquer app do mundo:"
>
> - "**C de Create** — criar, inserir um dado novo. Comando `INSERT`."
> - "**R de Read** — ler, consultar os dados. Comando `SELECT`."
> - "**U de Update** — atualizar um dado que já existe. Comando `UPDATE`."
> - "**D de Delete** — apagar um dado. Comando `DELETE`."
>
> "Olha o console: primeiro eu uso o `INSERT` pra criar a Ana na tabela, e depois o `SELECT` pra ler e ver
> que ela realmente ficou salva. Vou executar pra vocês verem."

👉 **AÇÃO:** clique em **▶ Executar** e mostre o registro da Ana aparecendo.

**[PERGUNTAR]**
> - "Se eu quero MUDAR o email da Ana, qual das 4 letras do CRUD eu uso?" *(U — Update)*
> - "E se eu quero remover a Ana de vez?" *(D — Delete)*
> - "Qual letra usei pra criar a Ana lá em cima?" *(C — Create, com o INSERT)*

> 🎯 **Momento chave — CRUD AO VIVO:**
> 👉 **MOSTRE NA TELA:** desça até a seção **"CRUD ao vivo"** do site.
>
> **[O QUE FALAR]**
> > "Agora vem a parte mais legal. Esqueça o código por um segundo — aqui a gente tem os 4 comandos do CRUD
> > funcionando de verdade, com botões. Vou fazer com vocês:"
> >
> > 1. **Create:** "Vou digitar um nome, um email e uma idade e clicar em Adicionar. Olha, apareceu na tabela!"
> > 2. **Read:** "Ler é justamente isso que a gente está vendo — a tabela mostrando todos os registros."
> > 3. **Update:** "Vou clicar em 'Editar' num aluno, mudar o nome e salvar. Viram? Ele atualizou."
> > 4. **Delete:** "E clicando em 'Apagar', o registro some da tabela."
>
> **[PERGUNTAR]**
> > - "Quem quer me dar um nome e um email pra eu cadastrar aqui na hora?" *(chame um aluno)*
> > - "Peço a um voluntário: qual desses botões representa o 'D' do CRUD?"

---

### ⏱️ 98–110 min — Aula 4: Sincronização de dados

👉 **MOSTRE NA TELA:** **Semana 9 → Aula 4** (o desenho 📱 ⇅ ☁️).

**[O QUE FALAR]**
> "Última parte de conteúdo. **Sincronizar** é uma palavra chique pra uma ideia simples: manter os dados
> IGUAIS em lugares diferentes. Normalmente entre o **aparelho** (local) e a **nuvem** (servidor)."
>
> "Por que isso importa? Porque assim, se você troca de celular, seus dados aparecem no novo. E tem uma
> mágica: quando você está **sem internet**, o app guarda tudo localmente e, quando a internet volta, ele
> manda pra nuvem. Às vezes rola um **conflito** — o mesmo dado mudou em dois lugares — e aí o app precisa
> decidir qual versão vale."
>
> "E olha que interessante: naquele CRUD ao vivo que a gente acabou de usar, os dados ficam salvos no navegador.
> Se eu recarregar a página agora... olha só, eles CONTINUAM lá! Isso é a ideia de persistência, o primeiro
> passo da sincronização."

👉 **AÇÃO:** recarregue a página (F5) e volte ao CRUD para mostrar que os dados continuam salvos.

**[PERGUNTAR]**
> - "Por que é útil o app conseguir guardar dados mesmo sem internet?"
> - "Se eu edito a mesma nota no celular e no computador ao mesmo tempo, o que pode dar errado?" *(conflito)*

---

## 🧪 ⏱️ 110–135 min — Console de código e prática livre

👉 **MOSTRE NA TELA:** seção **"Console de código livre"**.

**[O QUE FALAR]**
> "Agora é hora de brincar. Neste console dá pra escrever código de verdade e executar. Vou rodar esse exemplo
> que salva um dado e lê de volta — exatamente o tal do chave-valor que a gente viu lá no começo."

👉 **AÇÃO:** clique em **▶ Executar** e comente a saída linha por linha.

**[SUGESTÃO DE ATIVIDADE]**
> "Quem quiser vir aqui, pode mudar o nome no código e executar de novo pra ver a saída mudar.
> Vamos testar juntos: e se eu adicionar mais um usuário na lista, o que acontece com o 'Total de usuários'?"

**[PERGUNTAR]**
> - "O que vocês acham que vai aparecer se eu mudar 'Maria' por outro nome?"
> - "Se eu adicionar um terceiro usuário na lista, o número total vai mudar pra quanto?"

---

## ✅ ⏱️ 135–150 min — Quiz final e encerramento

👉 **MOSTRE NA TELA:** seção **"Quiz final"**.

**[O QUE FALAR]**
> "Pra fechar com chave de ouro, bora fazer um quiz rapidinho pra ver o que ficou. Vou ler cada pergunta,
> vocês pensam na resposta, e a gente marca junto aqui na tela. Pode responder em voz alta!"

👉 **AÇÃO:** leia cada pergunta, deixe os alunos responderem, marque a opção e clique em **"Ver meu resultado"**
no final. As explicações aparecem automaticamente — aproveite pra reforçar cada ponto.

**[Gabarito rápido para você, professor]**
1. Ele é perdido *(memória temporária some ao fechar)*.
2. Um valor único que identifica cada registro *(chave primária)*.
3. Criar, Ler, Atualizar, Apagar *(CRUD)*.
4. `SELECT`.
5. `escuro`.
6. Manter os dados iguais entre o aparelho e a nuvem *(sincronização)*.

**[ENCERRAMENTO — O QUE FALAR]**
> "É isso, pessoal! Hoje vocês aprenderam o que é armazenar dados, o que é um banco de dados e suas tabelas,
> os 4 comandos do CRUD — **Create, Read, Update, Delete** — e o que é sincronizar. Isso é a base de
> QUALQUER aplicativo que existe. Deem uma revisada nas explicações do quiz em casa. Obrigado pela atenção
> e até a próxima aula!"

---

## 🆘 Dúvidas que os alunos podem fazer (e respostas prontas)

- **"SQL é uma linguagem de programação?"**
  > "É uma linguagem, mas específica pra conversar com bancos de dados. Ela não faz app inteiro,
  > só cuida da parte dos dados."

- **"Qual a diferença entre banco de dados e o Excel?"**
  > "São parecidos na aparência (tabelas com linhas e colunas), mas o banco de dados aguenta muito mais
  > dados, é mais rápido pra buscar e vários programas podem usá-lo ao mesmo tempo."

- **"Meus dados no celular vão pra nuvem sempre?"**
  > "Só se o app estiver programado pra isso. Muita coisa fica só no aparelho (local). Depende de como
  > o app foi feito."

- **"O que é esse `localStorage` que apareceu?"**
  > "É o 'chave-valor' do navegador. Serve pra guardar coisas pequenas direto no seu computador, sem
  > precisar de internet. A gente usou ele pra salvar os usuários do CRUD."

---

## 🖥️ Como abrir o site

O projeto é **HTML, CSS e JavaScript puro**. É só abrir o `index.html` no navegador.
Arquivos do projeto:

- `index.html` — a página da aula (conteúdo, consoles e quiz).
- `styles.css` — a aparência (cores, layout).
- `script.js` — a parte interativa (consoles, CRUD ao vivo e quiz).
- `README.md` — **este roteiro** que você está lendo.

> Dica: no dia da aula, deixe o site já aberto em tela cheia e este roteiro aberto no celular ou numa aba do lado.
