# Semana 8 (S8) — Estruturas de Repetição: o loop `while`

Site de apoio para a aula (HTML, CSS e JS puros). Abra o arquivo **`index.html`**
no navegador e projete para os alunos. O site tem: teoria das 4 aulas, um
**quiz interativo** (que corrige na hora) e uma lista de **exercícios para os
alunos construírem o próprio código e rodarem no computador**.

> **Arquivos:** `index.html` (conteúdo) · `styles.css` (visual) · `script.js` (quiz).
> É só dar dois cliques no `index.html` — não precisa instalar nada.

---

# 🎤 ROTEIRO DA AULA (o que você vai falar) — 150 minutos

Este roteiro é o seu "colinha". Está escrito do jeito que você pode falar em voz
alta, com calma. Você **não precisa saber tudo de cor** — leia junto com os
alunos, mostre o site e vá fazendo as perguntas sugeridas. Se travar, respire e
diga: *"vamos descobrir isso juntos"*. Isso deixa a aula leve e humana.

**Como está organizado:** cada bloco tem ⏱️ tempo, 🗣️ o que falar e ❓ o que perguntar.

---

## ⏱️ Bloco 0 — Abertura e gancho (10 min)

🗣️ **Fale assim (pode adaptar com suas palavras):**

> "Bom dia, pessoal! Tudo certo com vocês? Hoje a nossa aula vai ser sobre uma
> das ideias mais poderosas da programação: fazer o computador **repetir tarefas
> pra gente**. Já pensou ter que escrever a mesma linha de código mil vezes? Seria
> horrível, né? Então hoje vocês vão aprender a dizer pro computador:
> *'repita isso pra mim enquanto for necessário'*. Isso se chama **loop**."

❓ **Pergunte para a turma (crie conversa, não precisa de resposta certa):**
- "Me deem um exemplo de algo que vocês repetem todos os dias até terminar?"
  (escovar os dentes, subir escadas, comer até o prato acabar...)
- "E o que faz vocês pararem de repetir?" (quando acaba, quando enche, quando cansa)

🗣️ **Amarre o gancho:**

> "Perfeito! Vocês acabaram de descrever um loop sem saber. Vocês repetem uma ação
> **enquanto** faz sentido, e param quando uma condição muda. O computador pensa
> exatamente assim. Hoje a palavra mágica é essa: **`while`**, que em inglês
> significa **'enquanto'**."

👉 Mostre no site o topo (o título grande **"O loop `while`"**) e a seção
**"Antes de tudo: o que é um loop?"**. Leia a analogia da escova de dentes com eles.

---

## ⏱️ Bloco 1 — Aula 1: Introdução ao `while` (25 min)

👉 Abra a seção **"Aula 1"** no site.

🗣️ **Explique a ideia central:**

> "O `while` repete um bloco de código **enquanto** uma condição for verdadeira.
> No instante em que essa condição vira falsa, ele para. Simples assim."

👉 Mostre o bloco de código com os 4 passos numerados (inicialização, condição,
corpo, atualização). Leia devagar **cada comentário numerado**.

🗣️ **Passe por cada passo com uma frase:**
- "Passo 1, a inicialização: eu crio a variável que vou controlar. Aqui, `contador = 1`."
- "Passo 2, a condição: `enquanto contador for menor ou igual a 3`. É o portão de entrada do loop."
- "Passo 3, o corpo: o que se repete. Aqui, imprimir o contador."
- "Passo 4, e esse é o MAIS importante: a atualização. Eu mudo o contador. Se eu esquecer disso, o loop nunca para!"

👉 Mostre a "saída do console" (1, 2, 3) e pergunte **antes** de revelar a explicação:

❓ **Pergunte:**
- "Por que ele parou no 3 e não imprimiu o 4?"
  (Resposta que você conduz: quando o contador vira 4, a condição `4 <= 3` fica
  falsa, então o loop para **antes** de imprimir.)

🗣️ **Feche com a comparação while × for:**

> "Uma dúvida clássica: quando usar `while` e quando usar `for`? Guardem esta
> frase: use `for` quando você **sabe** quantas vezes vai repetir. Use `while`
> quando você repete **até algo acontecer** e não sabe quantas vezes será."

💡 *Se sobrar tempo:* peça para um aluno "ser o computador" e executar o loop em
voz alta, dizendo o valor do contador a cada volta. É divertido e fixa muito.

---

## ⏱️ Bloco 2 — Aula 2: Contadores e loops sentinela (25 min)

👉 Abra a seção **"Aula 2"**.

### Parte A — Contador / acumulador (12 min)

🗣️ **Fale:**

> "Agora vamos usar o loop para **contar** e **somar** coisas. Um **contador** é
> uma variável que aumenta a cada volta. Um **acumulador** é uma variável que vai
> **guardando a soma**. São dois melhores amigos do `while`."

👉 Mostre o código que soma de 1 a 5 e dá 15.

❓ **Pergunte (deixe pensarem 10 segundos):**
- "Se a variável `soma` começa em zero e vai somando 1, 2, 3, 4, 5... qual vai ser
  o valor final?" (15)

🗣️ **Explique o acúmulo:** "Repare que `soma = soma + numero` significa
*'pegue o que já tinha e adicione o novo'*. É como colocar moedas num cofrinho."

### Parte B — Loop sentinela (13 min)

🗣️ **Fale:**

> "Às vezes a gente NÃO sabe quantas vezes o loop vai rodar. Depende do usuário.
> Por exemplo: um caixa de supermercado passa produtos **até** não ter mais nada
> na esteira. Esse 'sinal de parar' tem um nome bonito: **sentinela**."

👉 Mostre o código do loop sentinela (parar quando digitar `0`).

🗣️ **Chame atenção para o detalhe importante (a leitura em dois lugares):**

> "Olhem uma coisa esperta aqui: a gente pede o número **duas vezes** — uma antes
> do loop e outra no final. Isso garante que a condição sempre tenha um valor novo
> pra comparar. É um padrão que vocês vão usar muito."

❓ **Pergunte:**
- "Qual é a sentinela deste programa?" (o número 0)
- "O que aconteceria se a gente escolhesse o número 5 como sentinela?"

👉 **Pause e Responda:** peça para abrirem o **Quiz** no site e responderem as
questões 4 e 5 (sentinela e acumulador). Corrijam juntos clicando em **"Corrigir quiz"**.

---

## ☕ INTERVALO (10 min)

> "Vamos fazer uma pausa de 10 minutinhos. Bebam água, estiquem as pernas. Quando
> voltarem, vou mostrar o erro mais comum de quem está aprendendo loops — e como
> vocês vão saber consertar sozinhos."

---

## ⏱️ Bloco 3 — Aula 3: Depurando laços infinitos (20 min)

👉 Abra a seção **"Aula 3"**.

🗣️ **Crie o suspense:**

> "Agora o assunto mais temido... e o mais útil: o **laço infinito**. É quando o
> loop **nunca para** e o programa trava. Todo mundo que programa já passou por
> isso — inclusive eu. A boa notícia é que é fácil de identificar."

👉 Mostre o código que imprime `1, 1, 1, 1...` para sempre (esqueceram de atualizar
o contador). Mostre a saída infinita.

❓ **Pergunte ANTES de explicar:**
- "Olhando esse código, o que está faltando pra ele parar?"
  (Conduza: falta atualizar o `contador` dentro do loop.)

🗣️ **Ensine o checklist de depuração** (mostre a lista numerada no site e leia item por item):

> "Quando um loop travar, façam essas perguntas:
> 1. A variável da condição está sendo atualizada dentro do loop?
> 2. Ela está caminhando na direção certa?
> 3. O operador de comparação está certo?
> 4. E o truque de ouro: coloquem um `print()` dentro do loop pra ver o valor a cada volta."

🗣️ **Ensine o socorro:**

> "E se travar de verdade na hora de rodar? Calma. No terminal, apertem
> **Ctrl + C** que ele interrompe. Ninguém precisa fechar o computador no desespero!"
> (risos)

👉 **Pause e Responda:** peça para responderem a questão 3 do quiz (laço infinito).

---

## ⏱️ Bloco 4 — Aula 4: Desafio prático (média de notas) (25 min)

👉 Abra a seção **"Aula 4"**.

🗣️ **Apresente o desafio:**

> "Agora vamos juntar TUDO que aprendemos num programa de verdade: calcular a
> **média das notas** de um aluno. Vamos usar contador, acumulador e loop
> sentinela, tudo junto. Isso é o que um programa real faz."

👉 Mostre o código da média (encerra ao digitar `-1`).

🗣️ **Vá por partes, apontando cada pedaço:**
- "`soma` é o nosso **acumulador** — guarda o total das notas."
- "`quantidade` é o **contador** — conta quantas notas entraram."
- "O `-1` é a nossa **sentinela** — o sinal de que acabou."
- "No final, `media = soma / quantidade`."

❓ **Pergunte (essa é a pergunta de ouro):**
- "Por que tem um `if quantidade > 0` antes de dividir? O que pode dar errado sem ele?"
  (Conduza: se ninguém digitar nota e mandar `-1` de cara, `quantidade` fica 0, e
  **divisão por zero dá erro**. O `if` protege a conta.)

🗣️ **Reforce a lição de vida do programador:**

> "Guardem isso: **sempre protejam a divisão**. Pensar no caso em que 'não tem
> nada' é o que separa um código que quebra de um código profissional."

👉 **Pause e Responda:** questão 6 do quiz (o `if` da divisão por zero).

---

## ⏱️ Bloco 5 — Quiz completo + fechamento (25 min)

### Quiz (15 min)

🗣️ **Fale:**

> "Agora vamos fazer o quiz inteiro pra ver o que ficou. Podem responder no
> computador; ele corrige na hora e explica cada resposta. Sem medo de errar —
> errar aqui é de graça e a gente aprende junto."

👉 Deixe responderem, clique em **"Corrigir quiz"** e comente as explicações que
aparecem em verde/vermelho. Use o botão **"Recomeçar"** se quiser refazer.

### Exercícios para construir e rodar (7 min de orientação)

👉 Abra a seção **"Exercícios para construir e rodar"**.

🗣️ **Fale:**

> "Agora chegou a melhor parte: vocês vão **escrever o próprio código** e
> **rodar no computador** pra ver funcionando. Não tem jeito melhor de aprender
> loop do que construir um do zero, rodar, ver dar errado e consertar. Comecem
> simples, rodem, e vão ajustando até bater com a saída esperada."

👉 Explique **como rodar** (mostre o box de dica na seção): salvar o arquivo com
final `.py` e rodar com `python nome_do_arquivo.py`. Reforce o **Ctrl + C** para
parar se travar num laço infinito.

👉 Passe rapidamente por cada exercício mostrando o enunciado e a **saída esperada**
(contagem regressiva, números pares, soma de 1 a 100, tabuada, loop sentinela e o
desafio da maior nota). Explique que a "saída esperada" é a meta: o código deles
tem que produzir aquilo.

🗣️ **Incentive:**

> "Não precisa acertar de primeira. Rodem, comparem com a saída esperada e ajustem.
> Errar e corrigir é literalmente programar. O que não der tempo aqui, vocês
> terminam em casa."

> 💡 Dica: dá pra imprimir a lista com **Ctrl + P** e distribuir para a turma.

### Fechamento (3 min)

👉 Abra a seção **"Resumão da aula"** e leia os 5 pontos com eles.

🗣️ **Encerre assim:**

> "Fechando: `while` significa 'enquanto'. Todo loop precisa de início, condição,
> corpo e — o mais importante — **atualização**. Contador conta, acumulador soma,
> sentinela avisa a hora de parar. E se travar? **Ctrl + C** e checklist na mão.
> Vocês mandaram muito bem hoje. Semana que vem a gente continua. Valeu, pessoal!"

---

# 🗺️ Mapa de tempo (resumo rápido)

| Bloco | Conteúdo | Tempo |
|------|----------|-------|
| 0 | Abertura e gancho | 10 min |
| 1 | Aula 1 — Introdução ao `while` | 25 min |
| 2 | Aula 2 — Contadores e sentinela | 25 min |
| — | ☕ Intervalo | 10 min |
| 3 | Aula 3 — Laços infinitos | 20 min |
| 4 | Aula 4 — Desafio: média de notas | 25 min |
| 5 | Quiz + exercícios de código + fechamento | 25 min |
| | **Total** | **150 min** |

---

# ✅ Dicas para você (que está aprendendo junto)

- **Não precisa saber tudo.** Leia o site com os alunos. Ensinar lendo junto é honesto e funciona.
- **Erre na frente deles de propósito** (ex.: rode um laço infinito). Mostra que errar faz parte.
- **Faça perguntas antes de dar a resposta.** As perguntas ❓ deste roteiro já estão prontas pra isso.
- **Use as analogias** (escova de dentes, cofrinho, caixa de supermercado). Elas salvam qualquer explicação.
- **Se alguém perguntar algo que você não sabe:** "Ótima pergunta! Vou confirmar e trago na próxima aula." É totalmente válido.

Boa aula! 🚀
