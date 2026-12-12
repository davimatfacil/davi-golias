# Davi e Golias: jogo de plataforma

Jogo de plataforma 2D para a EBD, baseado em 1 Samuel 17. Davi passa por três fases curtas e, em cada uma, a criança vê o versículo (NAA) que conta aquela parte da história. Tudo está em um único arquivo, `index.html`, com HTML, CSS e JavaScript puros, desenhado num `<canvas>`. Não usa biblioteca nem imagem, então funciona no GitHub Pages ou abrindo o arquivo direto no navegador.

## As três fases

| Fase | O que a criança faz | Texto |
|---|---|---|
| 1. No campo | Junta 5 ovelhas e leva ao aprisco. O leão e o urso estão com dois cordeiros: ela pula em cima deles para espantá-los e livrar os cordeiros. | 1 Sm 17:34-35, e no fim o v. 37 |
| 2. No ribeiro | Pula de pedra em pedra sem cair na água e pega 5 pedras **lisas**, deixando as ásperas. | 1 Sm 17:40 |
| 3. No vale de Elá | Começa com a armadura de Saul (anda devagar) e a tira. Desvia das palavras de afronta do gigante e, perto de Golias, lança a pedra com a funda na hora certa. | 1 Sm 17:39, 45, 47 e 49 |

**Fidelidade ao texto.** Os versículos foram conferidos na NAA. Duas escolhas foram feitas pensando nas crianças, e é bom o professor saber delas:
- No v. 35-36, Davi mata o leão e o urso. No jogo, os animais **fogem** quando Davi pula neles. A ideia (Davi livra o cordeiro da boca do animal) continua; a violência fica de fora.
- O jogo termina quando Golias cai com o rosto no chão (v. 49). O v. 51 não aparece.

Na fase 3 a pedra que Davi lança é uma das que a criança pegou no ribeiro: se pegou 7, o alforje começa com 7.

**Estrelas.** Cada fase dá de 1 a 3 estrelas: `3 − erros`, com mínimo de 1. Erro é perder um coração, pegar uma pedra áspera ou errar a funda. O máximo do jogo é 9 estrelas.

---

## Como o código foi feito

O script, no fim do `index.html`, está dividido em 10 blocos numerados nos comentários. Abaixo vai a ideia de cada um, com as contas.

### 1. Tela e escala

O jogo sempre "pensa" numa tela de **960 × 540** (formato 16:9). O CSS estica o canvas para caber no aparelho. Em celulares com tela de alta densidade, multiplicamos o tamanho interno por `devicePixelRatio` (até 2) e usamos `ctx.setTransform(r,0,0,r,0,0)`. Assim o resto do código continua desenhando em 960 × 540, mas o resultado fica nítido.

Uma convenção importante do canvas: **o eixo y cresce para baixo**. O topo da tela é `y = 0` e o chão está em `y = 460`. Por isso "pular" é dar velocidade **negativa** em y.

### 2. Sons sem arquivos

Cada som é gerado na hora com a Web Audio API: um oscilador (a "nota") ligado a um controle de volume que cai exponencialmente até quase zero:

```js
g.gain.setValueAtTime(vol, t);
g.gain.exponentialRampToValueAtTime(.0001, t + dur);
```

Uma subida de notas (523, 659, 784, 1047 Hz, que são dó, mi, sol e dó da oitava de cima) vira a música de vitória. O navegador só deixa tocar som depois de um clique, por isso o áudio é ligado no botão "Começar".

### 3. Controles

O jogo não reage a "apertou a tecla" na hora. Ele guarda **o estado** de cada controle (`tecla.esq`, `tecla.dir`, `tecla.acao`), e a física lê esse estado a cada passo. Teclado e botões de toque escrevem no mesmo lugar, por isso o resto do código nem sabe se a criança está no computador ou no celular.

O botão de ação é um só: pula durante a fase e, perto de Golias, lança a pedra.

### 4. As fases são dados

Cada fase é um objeto numa lista (`FASES`): largura, cores, chão, plataformas, ovelhas, pedras, animais. Por exemplo, o chão do ribeiro é:

```js
solidos:[{x:0,y:460,w:420,h:80},{x:1300,y:460,w:260,h:80},{x:2400,y:460,w:400,h:80}],
agua:[{x:420,w:880},{x:1560,w:840}],
```

Isto é: margem esquerda de 0 a 420, água de 420 a 1300, uma ilha de 1300 a 1560, água de novo e a margem direita a partir de 2400. Para mudar a fase, mexe-se só nesses números, não no código.

No começo de cada fase o jogo faz `structuredClone(FASES[n])`, uma **cópia** da fase. O jogo mexe na cópia (ovelha recolhida, pedra que se move) e a lista original fica intacta para a próxima tentativa.

### 5. Estado do jogo

Variáveis que dizem "onde estamos": número da fase, o jogador, corações, erros, ovelhas, pedras. E uma variável `estado`, que diz o que o laço deve fazer agora:

`cartao` (mensagem na tela) → `jogando` → `funda` (mirando) → `voando` (pedra no ar) → `caindo` (Golias cai) → `fim`.

Esse jeito de organizar se chama **máquina de estados**: em cada estado o jogo faz uma coisa diferente, e só alguns eventos levam de um estado ao outro.

### 6. Física: gravidade, pulo e colisão

Três números controlam tudo:

```js
const GRAV = 1800;  // px/s²: aceleração para baixo
const VEL  = 240;   // px/s: velocidade andando
const PULO = 680;   // px/s: velocidade inicial do pulo, para cima
```

A cada passo de tempo `dt`, a **gravidade muda a velocidade** e a **velocidade muda a posição**:

```js
j.vy = j.vy + GRAV * dt;
j.y  = j.y  + j.vy * dt;
```

**Que altura tem o pulo?** É a mesma conta do lançamento vertical da Física. No topo a velocidade é zero, então

> altura = v² / (2g) = 680² / (2 × 1800) = 462 400 / 3 600 ≈ **128 px**

O tempo para subir é v/g = 680/1800 ≈ 0,378 s. Para subir e descer, o dobro: **0,756 s**. Nesse tempo Davi anda 240 × 0,756 ≈ **181 px** para o lado. Esses dois números (128 de altura, 181 de distância) decidiram onde cada plataforma e cada pedra do rio foi colocada: nenhum buraco tem mais de 181 px, nenhum degrau tem mais de 128.

No teste, o pulo medido deu **122,8 px**, e não 128,4. A diferença não é erro: o computador não calcula o movimento contínuo, ele dá passinhos de 1/60 s. Como a velocidade é atualizada antes da posição, em cada passo Davi sobe um pouco menos do que subiria no movimento contínuo. A perda total é cerca de metade de um passo de velocidade: v·dt/2 = 680 × (1/60) / 2 ≈ 5,7 px. E 128,4 − 5,7 = 122,7. A conta fecha.

**Colisão de retângulos.** Tudo no jogo é tratado como um retângulo (x, y, largura, altura). Dois retângulos se encostam quando se sobrepõem **nos dois eixos ao mesmo tempo**:

```js
function sobrepoe(a, b){
  return a.x < b.x + b.w && a.x + a.w > b.x &&   // sobrepõem na horizontal
         a.y < b.y + b.h && a.y + a.h > b.y;     // e na vertical
}
```

Exemplo: Davi em x = 100 com largura 28 ocupa de 100 a 128. Uma pedra em x = 120 com largura 18 ocupa de 120 a 138. Como 100 < 138 e 128 > 120, eles se sobrepõem na horizontal. Se também se sobrepuserem na vertical, encostaram.

**Um eixo de cada vez.** Primeiro movemos Davi só na horizontal e, se ele entrou numa parede, o empurramos de volta para a borda dela. Depois movemos só na vertical e, se ele entrou no chão, o colocamos em cima (`j.y = chao.y - j.h`) e zeramos a velocidade. Separar os eixos evita a dúvida "bati de lado ou de cima?".

**Plataformas de mão única.** As tábuas e as pedras do rio só seguram quem vem **de cima**. A regra é: Davi está caindo (`vy ≥ 0`) e, no passo anterior, os pés estavam acima do topo da plataforma (`pesAntes <= p.y`). Assim dá para pular de baixo e atravessar a tábua.

**Duas ajudas que deixam o jogo justo:**
- *Tempo do coiote:* Davi ainda pode pular até 0,1 s depois de sair da beirada. Sem isso, a criança aperta "no limite" e cai.
- *Memória do pulo:* um toque feito até 0,12 s antes de pousar fica guardado e o pulo sai assim que ele pousa.

Os dois são só contadores que diminuem a cada passo: `j.coyote = j.noChao ? .1 : j.coyote - dt`.

**Armadura de Saul.** Com a armadura, a velocidade é multiplicada por 0,45 (240 × 0,45 = 108 px/s) e o pulo por 0,65. Depois de alguns passos, Davi a tira (v. 39) e volta ao normal.

### 7. O que acontece em cada fase

**Campo: pular em cima ou encostar de lado?** Quando Davi encosta no leão, olhamos onde estavam os pés dele no passo anterior. Se estava caindo e os pés estavam acima das costas do leão (com uma folga de 14 px), foi um pulo por cima: o leão foge e solta o cordeiro, que vira uma ovelha comum para recolher. Se não, foi de lado: Davi perde um coração, é empurrado para trás e fica 1,5 s piscando, sem poder levar outro dano.

**Ribeiro: pedras que se movem.** Duas pedras do rio vão e voltam com um seno:

> x = x₀ + dx · sen(2π · t / período)

Para a pedra com x₀ = 1640, dx = 70 e período de 3 s: em t = 0 ela está em 1640; em t = 0,75 s, sen(π/2) = 1 e ela está em 1710; em t = 2,25 s, sen(3π/2) = −1 e ela está em 1570. Quem está em cima é levado junto: a cada passo somamos a Davi o quanto a pedra andou (`p.dx`).

**Vale: palavras de afronta.** As palavras saem da direita em intervalos cada vez menores conforme Davi avança. O "progresso" vai de 0 a 1:

> progresso = (x − 500) / 1450, limitado entre 0 e 1
> intervalo = 1,9 − 0,7 × progresso   (de 1,9 s até 1,2 s)
> velocidade = 190 + 130 × progresso  (de 190 até 320 px/s)

Assim a dificuldade cresce aos poucos. As palavras de baixo (60% das vezes) obrigam a pular; as de cima passam por cima de quem fica no chão.

**A funda.** Uma marca vai e volta numa barra de 0 a 1. Usamos uma **onda triangular**, que tem velocidade constante (um seno ficaria rápido demais no meio):

> f = (t · v) mod 2   e   marca = 1 − |f − 1|

Com v = 0,8: em t = 0,5 s, f = 0,4 e a marca está em 1 − |0,4 − 1| = 0,4. Em t = 1,25 s, f = 1 e a marca está em 1 (ponta direita). Em t = 2,5 s, f = 0 e ela voltou ao 0.

A faixa verde vai de 0,41 a 0,59, isto é, 18% da barra. Acertar é apertar quando |marca − 0,5| < 0,09. A cada erro, a marca fica 15% mais lenta (`mira.vel *= .85`), então ninguém fica preso.

**O voo da pedra.** A pedra vai em linha reta de Davi até a testa de Golias e ganha uma "barriga" para cima:

> x = x₀ + (x₁ − x₀) · t
> y = y₀ + (y₁ − y₀) · t − 60 · sen(π · t),   com t de 0 a 1

Em t = 0,5 o termo sen(π/2) = 1 levanta a pedra 60 px; em t = 0 e t = 1 ele vale zero, então a pedra sai da mão e chega no alvo.

**Golias cai.** O desenho de Golias gira em torno dos pés (`ctx.rotate(-golAng)`) até 90° (π/2), caindo para a frente, "com o rosto no chão" (v. 49). Como o corpo tem largura, ao deitar metade dele entraria no chão; por isso o desenho sobe `26 · sen(ângulo)`, que é metade da largura da couraça.

### 8. O laço do jogo

O navegador chama `quadro()` cerca de 60 vezes por segundo, mas isso varia: um celular lento pode chamar 30 vezes. Se a física usasse o tempo real de cada quadro, Davi pularia diferente em cada aparelho. Por isso usamos **passo fixo**:

```js
acumulado += dt;
while (acumulado >= PASSO){ atualizar(PASSO); acumulado -= PASSO; }
desenhar();
```

Num celular a 30 quadros por segundo, cada quadro dura 1/30 s e o `while` roda **2 passos** de 1/60 s. Num monitor a 60, roda 1. A física é sempre a mesma.

A **câmera** segue Davi, deixando-o a 40% da largura da tela, e não passa das bordas da fase. Ela não pula direto para o alvo; anda uma fração do caminho a cada passo:

> cam = cam + (alvo − cam) × 8 × dt

Com dt = 1/60, ela anda 8/60 ≈ 13% do que falta em cada passo, o que dá um movimento suave.

### 9. Desenho

Tudo é desenhado com formas simples: retângulos, elipses e caminhos. Davi é uma túnica (trapézio), uma cabeça (círculo) e cabelo ruivo (v. 42 diz que ele era ruivo). Antes de desenhar o "mundo", fazemos `ctx.translate(-cam, 0)`: a câmera é só um deslocamento de tudo para a esquerda.

Os morros do fundo andam a 30% da velocidade da câmera, e as nuvens a 15%. Isso se chama **paralaxe**: o que está longe parece andar mais devagar, e o cérebro lê isso como profundidade.

### 10. Cartões

As mensagens (abertura da fase, fim da fase, vitória) são HTML comum por cima do canvas, porque texto longo fica melhor em HTML do que desenhado no canvas. A função `mostrarCartao({...})` preenche título, versículo, missão e estrelas e diz o que o botão faz.

---

## Como foi testado

No fim do script há um "gancho", `window.JOGO`, que não muda nada no jogo. Ele deixa um programa de teste chamar `atualizar()` passo a passo, apertar teclas e ler o estado. Com ele, um teste em Node.js (com o pacote `canvas`, que desenha de verdade e salva PNG) conferiu:

- Altura do pulo (122,8 px) e alcance (180 px), batendo com as contas acima.
- Que cada salto do caminho é possível: do chão para cada tábua, de cada pedra do rio para a próxima (inclusive esperando a pedra que se move chegar), os buracos e as rochas do vale.
- Que as ovelhas, os cordeiros e as 7 pedras lisas podem ser recolhidos; que pular em cima do leão o espanta sem perder coração; que encostar de lado tira um coração.
- Que cair na água ou no buraco tira um coração e volta para o último ponto seguro; que sem corações aparece "Os corações acabaram".
- Que errar a funda gasta uma pedra e volta para a mira, e acertar derruba Golias e mostra a vitória.

O som e o jeito dos botões de toque num celular de verdade não foram testados por programa; vale jogar uma vez no celular e no projetor da sala.

## Como publicar no GitHub Pages

1. Crie um repositório público (por exemplo `davi-golias`) e envie `index.html` e `README.md`.
2. Em **Settings > Pages**, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
3. Em um ou dois minutos o jogo fica em `https://SEU-USUARIO.github.io/davi-golias/`.
