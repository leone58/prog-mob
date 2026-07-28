# Semana 15 — Componentes Avançados de Interface

Site de apoio para uma aula de **150 minutos** sobre:

1. Componentes personalizados
2. Animações avançadas
3. Gerenciamento de estados complexos
4. Integração com APIs gráficas

Além de um **console de código** interativo e um **quiz** de 10 perguntas.

## Como abrir

É um site em **HTML, CSS e JS puro**. Basta abrir o arquivo `index.html` no navegador (dois cliques). Não precisa instalar nada.

Arquivos:
- `index.html` — a página
- `style.css` — o visual
- `script.js` — a interatividade (componentes, animações, carrinho, canvas, console e quiz)

---

# ROTEIRO DA AULA (o que você, professor, vai falar)

> Este roteiro é o seu "colinha". Está escrito de um jeito bem natural, como se você estivesse conversando com a turma. Você pode ler quase do jeito que está. Os tempos são só uma sugestão para caber nos 150 minutos. As perguntas em **negrito** são para você fazer para a turma e deixar eles responderem antes de você continuar.

## Divisão do tempo (resumo)

| Bloco | Tema | Tempo |
|------|------|-------|
| Abertura | Boas-vindas e o que veremos hoje | 10 min |
| Parte 1 | Componentes personalizados | 30 min |
| Parte 2 | Animações avançadas | 30 min |
| Intervalo | Pausa | 10 min |
| Parte 3 | Gerenciamento de estados | 30 min |
| Parte 4 | APIs gráficas (canvas) | 25 min |
| Console | Praticar código juntos | 10 min |
| Quiz | Revisão em forma de jogo | 15 min |
| **Total** | | **150 min** |

---

## ABERTURA (10 minutos)

> "Bom dia, pessoal! Tudo bem com vocês? Deixa eu esperar todo mundo se acomodar... Beleza. Então, hoje a nossa aula é sobre **Componentes Avançados de Interface**. Calma com o nome, que parece complicado mas eu prometo que vai fazer sentido no final."

> "A ideia de hoje é a gente aprender a construir peças de tela mais espertas: pedaços que a gente reaproveita, coisas que se mexem na tela (animações), como controlar as informações que mudam enquanto a pessoa usa o site, e como desenhar coisas na tela com código."

> "E o mais legal: eu preparei um site onde tudo isso está funcionando de verdade. A gente vai mexer junto, apertar botões e ver acontecer. No final tem até um quiz pra ver quem tava prestando atenção, hein!"

**Pergunte para a turma (para engajar):**
- **"Quem aqui já reparou que num site o botão de 'curtir' aparece igualzinho em vários lugares? Vocês acham que a pessoa escreveu esse botão do zero cada vez?"**
- Deixe eles palpitarem. A resposta que a gente quer chegar: "não, ela criou uma vez e reaproveitou". Isso já abre o gancho para a Parte 1.

> "Então é exatamente isso que a gente vai ver primeiro. Bora lá!"

*(Mostre o site na tela, role a página do topo mostrando os 4 cards do início.)*

---

## PARTE 1 — Componentes personalizados (30 minutos)

*(Role a página até a seção "Aula 1".)*

> "Vamos começar pela ideia de **componente**. Um componente é só isto: um pedacinho de interface que a gente cria e reaproveita. Um card, um botão, um alerta... em vez de ficar copiando e colando o mesmo código toda hora, a gente cria uma vez e usa em vários lugares."

**Pergunte:**
- **"Por que vocês acham que copiar e colar o mesmo código dez vezes é uma má ideia?"**
- Guie a resposta: se precisar mudar uma coisinha, você teria que mudar em dez lugares — e é fácil esquecer um. Com componente, você muda em um lugar só.

> "No card ali do lado (aponte para o exemplo ao vivo) eu tenho um componente de 'card'. Olha só, tem um campo de título e um de texto. Vou trocar aqui..."

*(Mude o texto nos campos "Título" e "Texto" e clique em "Adicionar outro card". Mostre que aparecem vários cards com o mesmo formato.)*

> "Viu? Cada card novo nasce com a mesma cara, o mesmo formato, mas com o conteúdo que eu quiser. Eu escrevi o 'molde' uma vez só."

> "Uma coisa avançada e muito legal: o navegador deixa a gente **inventar tags HTML novas**. Isso se chama Web Components. Em vez de sempre usar `<div>`, eu posso criar uma tag chamada `<meu-card>`."

*(Abra o "Ver o código deste componente" clicando na setinha.)*

> "Repara aqui no código: eu crio uma classe, digo o que ela desenha na tela, e no final essa linha aqui — `customElements.define('meu-card', ...)` — é o que 'ensina' o navegador a entender a minha tag nova. A partir daí eu escrevo `<meu-card>` e funciona como se fosse uma tag oficial do HTML."

**Pergunte:**
- **"Se a gente quisesse um componente de 'aviso de erro' que aparece em vários lugares do site, o que ele precisaria ter? Que informações mudariam de um aviso pro outro?"**
- (Respostas esperadas: a mensagem, talvez a cor, o ícone. O importante é eles perceberem que o "molde" é fixo e o "conteúdo" varia.)

> "Perfeito. Então guardem essa ideia: **componente = molde reaproveitável**. Isso é a base de tudo que vem depois."

---

## PARTE 2 — Animações avançadas (30 minutos)

*(Role até a seção "Aula 2".)*

> "Agora vamos deixar as coisas se mexerem! Animação não é só enfeite — ela ajuda a pessoa a entender o que está acontecendo. Quando um menu desliza pra dentro, quando um botão 'pisca' ao ser clicado, isso dá uma sensação de que o site está vivo e responde à gente."

> "Existem basicamente três jeitos de animar:"
> - "**Transition**: quando eu quero uma mudança suave entre dois estados. Tipo, a cor do botão muda devagarinho quando passo o mouse."
> - "**Keyframes**: quando a animação tem vários passos. Tipo pular: sobe, desce, sobe de novo."
> - "**JavaScript**: quando eu preciso de controle total, animação que reage a cliques, arrastar, etc."

> "Bora ver isso funcionando. Olha esse quadradinho aqui do lado."

*(Clique nos botões "Pulsar", "Girar", "Tremer", "Quicar" um de cada vez, deixando a turma ver cada efeito.)*

> "Cada botão desses aplica uma animação diferente no quadrado. E olha, eu ainda posso controlar a **velocidade** nesse controle deslizante aqui."

*(Arraste o controle de velocidade e mostre a animação ficando mais rápida ou mais lenta.)*

**Pergunte:**
- **"Em qual desses momentos uma animação AJUDA o usuário, e em qual ela só ATRAPALHA? Vocês já viram algum site com animação irritante?"**
- (Deixe eles darem exemplos. A lição: animação em excesso cansa; use com propósito.)

*(Abra o código de exemplo do `@keyframes`.)*

> "Aqui no código, esse bloco `@keyframes pulse` descreve os passos: no começo (0%) o tamanho é normal, no meio (50%) ele cresce, e no fim (100%) volta ao normal. Depois eu só falo pro elemento: 'use essa animação, com duração de 1 segundo, para sempre'. Simples assim."

> "A dica de ouro é: animação boa é rápida e sutil. Ninguém quer esperar 5 segundos um menu abrir."

---

## INTERVALO (10 minutos)

> "Beleza, gente! A gente já viu metade. Que tal darmos uma pausa de uns 10 minutinhos? Bebam uma água, estiquem as pernas, e já já a gente volta pra parte que eu acho a mais interessante: como controlar as informações que mudam na tela."

---

## PARTE 3 — Gerenciamento de estados complexos (30 minutos)

*(Role até a seção "Aula 3".)*

> "Bem-vindos de volta! Agora vem um conceito que parece abstrato mas é super importante: **estado**."

> "Estado é toda informação que **muda** enquanto a pessoa usa o site. Pensa num carrinho de compras: o que tem dentro dele muda o tempo todo — a pessoa adiciona, remove, muda de ideia. Isso é estado. O menu estar aberto ou fechado também é estado."

**Pergunte:**
- **"Me deem exemplos de 'estado' num aplicativo que vocês usam. O que muda enquanto vocês estão usando o Instagram, ou um joguinho?"**
- (Respostas: número de curtidas, mensagens novas, pontuação, vidas no jogo... tudo isso é estado.)

> "Olha esse mini-carrinho de compras aqui do lado. Vou adicionar uns itens..."

*(Clique em "Adicionar" em alguns produtos. Mostre o carrinho atualizando o número, a lista e o total.)*

> "Reparem que quando eu adiciono, TRÊS coisas mudam sozinhas: o número lá em cima, a lista de itens, e o total lá embaixo. Eu não atualizei cada uma na mão. Por quê?"

> "Porque existe uma regrinha de ouro no gerenciamento de estado: **uma única fonte da verdade**. Eu guardo tudo num lugar só — a lista de itens — e toda vez que ela muda, eu mando a tela se redesenhar inteira com base nela. A tela é sempre um *espelho* do estado."

*(Remova um item clicando no ✕ e clique em "Limpar carrinho" para mostrar o estado voltando a zero.)*

*(Abra o código do padrão "estado → render".)*

> "Olha o código: tem um objeto chamado `estado` que guarda os itens. A função `adicionar` faz duas coisas: primeiro mexe no estado, depois chama `render()`. E o `render()` desenha a tela do zero com base no que tem no estado. Sempre nessa ordem: **mudou o estado → redesenha a tela**."

**Pergunte:**
- **"Por que vocês acham que é mais seguro ter UM lugar só guardando a informação, em vez de espalhar por vários?"**
- (Resposta: porque se a informação estiver em vários lugares, eles podem ficar diferentes um do outro — 'dessincronizados'. Com uma fonte só, nunca dá conflito.)

> "Essa ideia — estado num lugar só, tela como espelho do estado — é o coração de ferramentas famosas como React, Vue, etc. Vocês estão aprendendo o conceito por trás de tudo isso."

---

## PARTE 4 — Integração com APIs gráficas (25 minutos)

*(Role até a seção "Aula 4".)*

> "Última parte de conteúdo novo! Vamos falar de **APIs gráficas**. Calma, 'API' aqui é só um nome chique pra 'um conjunto de comandos que a gente usa'. Uma API gráfica é um conjunto de comandos pra **desenhar** na tela usando código."

> "O navegador tem uma nativa, que se chama `<canvas>`. Pensa nele como uma folha de desenho em branco. O JavaScript é o lápis: a gente manda comandos tipo 'desenhe um círculo aqui', 'pinte uma barra ali'."

> "Olha só, vou mandar ele desenhar um gráfico de barras."

*(Clique no botão "Gráfico de barras". Depois em "Círculos". Mude a cor no seletor e desenhe de novo.)*

> "Repara que eu não desenhei isso 'na mão'. Eu dei comandos e o código desenhou. Posso até clicar dentro do quadro pra pintar um ponto onde eu quiser."

*(Clique em vários pontos dentro do canvas para pintar bolinhas.)*

**Pergunte:**
- **"Onde vocês já viram gráficos desenhados assim? Pensem em apps de banco, de saúde, de jogos..."**
- (Respostas: gráficos de gastos, batimentos cardíacos, jogos inteiros são desenhados no canvas.)

*(Abra o código do canvas.)*

> "No código, a primeira coisa que a gente faz é pegar o 'pincel' com `canvas.getContext('2d')`. Depois é só mandar comandos: `arc` desenha um círculo, `fillRect` desenha um retângulo, `fillStyle` escolhe a cor. É literalmente dar ordens de desenho, uma por uma."

> "E é assim que jogos, gráficos e até editores de foto funcionam por baixo dos panos."

---

## CONSOLE — praticar código juntos (10 minutos)

*(Role até a seção "Console de código".)*

> "Agora quero que a gente pratique um pouquinho de código de verdade. Esse console aqui executa JavaScript na hora e mostra o resultado embaixo."

> "Vou clicar em 'Variáveis' pra carregar um exemplo... e agora 'Executar'."

*(Clique no exemplo "Variáveis" e depois em "▶ Executar". Mostre a saída.)*

> "Viu? O `console.log` é o jeito de a gente 'imprimir' um valor pra ver o que está acontecendo. É a ferramenta que todo programador usa pra entender o próprio código."

*(Faça o mesmo com "Loop", "Função" e "Array".)*

**Atividade com a turma:**
- **"Vamos mudar juntos: e se no loop, em vez de ir até 5, a gente for até 10? Alguém arrisca o que vai acontecer?"**
- Mude o número no código ao vivo e execute para confirmar o palpite deles.
- **"E se eu trocar o nome dentro da função? O que vai aparecer?"**

> "Percebam como é rápido testar uma ideia: muda, executa, vê o resultado. Programar é muito isso — experimentar."

---

## QUIZ — revisão em forma de jogo (15 minutos)

*(Role até a seção "Quiz".)*

> "Chegou a hora da verdade! Preparei 10 perguntas sobre tudo que a gente viu hoje. Algumas têm até trechinhos de código pra vocês lerem. Vamos responder juntos?"

**Como conduzir:**
- Leia cada pergunta em voz alta.
- **Peça para a turma votar** (na mão, ou gritando a letra) antes de você marcar a resposta no site.
- Marque a resposta e, quando terminar, clique em **"Corrigir quiz"**. As certas ficam verdes, as erradas vermelhas, e aparece uma explicação em cada uma.
- Aproveite as explicações que aparecem para reforçar o conteúdo.

> "Boa, pessoal! Olha nossa nota aí em cima. Quem acertou tudo? Palmas pra vocês!"

*(Se quiser refazer com outra turma ou repetir, clique em "Refazer".)*

---

## FECHAMENTO (dentro do tempo do quiz)

> "Então, pra fechar: hoje a gente viu que dá pra criar **componentes** reaproveitáveis (nossos moldes), deixar a tela viva com **animações**, controlar as informações que mudam com **gerenciamento de estado** (uma fonte da verdade, a tela como espelho), e **desenhar** na tela com APIs gráficas como o canvas."

**Pergunta final para reflexão:**
- **"De tudo que vimos hoje, qual foi a parte que mais surpreendeu vocês? E onde vocês imaginam usar isso num projeto de vocês?"**

> "Foi um prazer enorme, pessoal! Qualquer dúvida podem me chamar. Até a próxima aula!"

---

## Colinha rápida (se der branco no meio da aula)

- **Componente** = molde de interface reaproveitável (ex.: `<meu-card>`). Cria uma vez, usa em vários lugares.
- **Custom Element** = tag HTML nova, registrada com `customElements.define()`.
- **Transition** = mudança suave entre dois estados. **Keyframes** = animação com vários passos.
- **Estado** = informação que muda com o uso. Regra: uma fonte da verdade → `render()` desenha a tela.
- **API gráfica / canvas** = desenhar na tela por código. Pega o "pincel" com `getContext('2d')`.
- **console.log()** = imprime valores para você enxergar o que o código está fazendo.

Boa aula! 🎓
