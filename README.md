<style>
  body {
    background: linear-gradient(135deg, #dbeafe 0%, #e0e7ff 50%, #ede9fe 100%) !important;
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif !important;
    color: #1e293b !important;
  }

  /* Banner principal do topo */
  .page-header {
    background: linear-gradient(120deg, #312e81 0%, #4f46e5 55%, #0284c7 100%) !important;
    padding: 3.5rem 2rem !important;
    box-shadow: 0 8px 24px rgba(49, 46, 129, 0.25) !important;
  }

  /* Título gigante e branco no banner */
  .project-name {
    color: #ffffff !important;
    font-size: 3.2rem !important;
    font-weight: 800 !important;
    letter-spacing: -0.02em !important;
    text-shadow: 0 3px 12px rgba(0, 0, 0, 0.25) !important;
    border: none !important;
    margin-bottom: 0.6rem !important;
  }

  /* Subtítulo claro e legível */
  .project-tagline {
    color: #e0e7ff !important;
    font-size: 1.35rem !important;
    font-weight: 400 !important;
    opacity: 0.95 !important;
    border: none !important;
    max-width: 720px !important;
    margin: 0 auto !important;
  }

  /* Esconde o botão "View on GitHub" para ficar limpo para as professoras */
  .page-header .btn {
    display: none !important;
  }

  /* Área principal de leitura */
  .main-content {
    background-color: #ffeed0 !important;
    max-width: 880px !important;
    margin: 32px auto !important;
    padding: 40px 48px !important;
    border-radius: 24px !important;
    box-shadow: 0 12px 32px rgba(30, 41, 59, 0.10) !important;
    border: 1px solid #c7d2fe !important;
  }

  .main-content h1 {
    font-size: 2.1rem !important;
    color: #312e81 !important;
    border-bottom: 2px solid #c7d2fe !important;
    padding-bottom: 10px !important;
  }

  .main-content h2 {
    color: #1e1b4b !important;
    border-bottom: 2px solid #c7d2fe !important;
    padding-bottom: 8px !important;
  }

  .main-content h3 {
    background-color: #e8eeff !important;
    color: #1e1b4b !important;
    padding: 10px 16px !important;
    border-radius: 12px !important;
    border-left: 5px solid #4f46e5 !important;
  }

  img {
    border-radius: 14px !important;
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.08) !important;
    margin: 12px 0 !important;
  }

  details {
    background-color: #ecfdf5 !important;
    border: 1px solid #a7f3d0 !important;
    border-radius: 12px !important;
    padding: 12px 16px !important;
    margin-top: 10px !important;
  }

  summary {
    cursor: pointer !important;
    font-weight: 600 !important;
    color: #065f46 !important;
  }

  .page-header .btn,
  .site-footer {
  display: none !important;
  }
</style>


# 🚀 Guia Prático: Primeiros Passos com o micro:bit

Material de apoio criado para auxiliar no aprendizado da lógica de programação em blocos com o **BBC micro:bit** de forma simples, visual e prática.

---

## 🧠 O que é o micro:bit?

O **BBC micro:bit** é uma pequena placa programável criada para ensinar pensamento computacional e robótica educacional. Mesmo sem conectar fios ou sensores externos, ele já possui vários recursos integrados:

* **Matriz de 25 LEDs (5x5):** Tela onde exibimos textos, números, ícones e animações.
* **Botões A e B:** Entradas físicas que detectam cliques individuais ou simultâneos (`A+B`).
* **Acelerômetro:** Sensor interno que detecta movimento, inclinação e quando a placa é agitada (`em agitar`).
* **Sensores Internos:** Termômetro (temperatura), bússola, sensor de luz e microfone/alto-falante (na versão V2).
* **Pinos de Conexão (`0`, `1`, `2`, `3V`, `GND`):** Permitem ligar LEDs externos, sensores de distância, motores e materiais condutivos (como massinha ou papel alumínio).

<img src="imagens/Micro bit.png" alt="Micro:bit" width="240">

---
## 💻 Onde programar? (Site Oficial)

Não é preciso instalar nenhum programa no computador. Toda a programação é feita gratuitamente pelo navegador no editor oficial da Microsoft:

1. Acesse o site: **[makecode.microbit.org](https://makecode.microbit.org/)**
2. Clique no botão azul **Novo Projeto** (ou *New Project*), dê um nome para a sua atividade e clique em **Criar**.
3. Se o site abrir em inglês, clique no ícone de **engrenagem (⚙️)** no canto superior direito, vá em **Language** e escolha **Português (Brasil)**.

### Como a tela do MakeCode é dividida:
* **À esquerda (Simulador):** Mostra um micro:bit virtual que funciona em tempo real. Você pode testar tudo na tela antes mesmo de conectar a placa física.
* **No meio (Gavetas de Blocos):** É a caixa de ferramentas colorida onde ficam os comandos separados por função.
* **À direita (Área de Trabalho):** É o espaço branco onde você arrasta e encaixa os blocos como peças de quebra-cabeça.

<img src="imagens/makecode.jpeg" alt="Makecode" width="1000">

---

## 🧩 Como funciona a Lógica de Programação em Blocos?

Programar nada mais é do que dar uma **sequência de instruções passo a passo** para o computador executar. No MakeCode, essa lógica funciona com três pilares principais:

### 1. Eventos (O "Gatilho")
O micro:bit fica esperando algo acontecer para agir. Todo programa começa com um bloco de evento (aqueles com o topo arredondado que envolvem outros blocos), como:
* *"Quando a placa ligar (`ao iniciar`)..."*
* *"Quando alguém apertar o botão A (`no botão A pressionado`)..."*

### 2. Sequência (A Ordem Importa)
Os blocos encaixados um embaixo do outro são lidos **de cima para baixo**, um de cada vez.
* Se você colocar `mostrar ícone ❤️`, depois `pausa (ms) 1000` e depois `limpar tela`, o coração aparece por 1 segundo e apaga.
* Se esquecer a `pausa`, o computador faz tudo tão rápido que o olho humano nem percebe o desenho piscando.

### 3. Decisões e Repetições
Para o programa ficar inteligente, usamos regras do dia a dia:
* **Condicionais (`se ... então`):** Fazem a placa tomar decisões. *Exemplo: **Se** a temperatura for maior que 30, **então** mostre uma carinha triste.*
* **Repetições / Laços (`sempre`, `repita`):** Evitam que você tenha que montar os mesmos blocos várias vezes quando quer que uma animação ou leitura de sensor aconteça continuamente.

---

## 🎨 Guia Completo das Gavetas do MakeCode

No editor MakeCode, os blocos são separados por cores conforme a sua função. Veja o que cada gaveta faz e os blocos mais utilizados em sala de aula:

### 🔵 Básico (Tela, Tempo e Fluxo)
* **`ao iniciar`**: Roda os blocos apenas **1 vez** quando a placa é ligada.
* **`sempre`**: Repete os blocos continuamente enquanto o micro:bit estiver ligado.
* **`mostrar número`**: Exibe um número ou o valor de uma variável na tela.
* **`mostrar string`**: Exibe uma palavra ou frase rolando nos LEDs.
* **`mostrar ícone`**: Mostra desenhos prontos (coração, carinha, certo, errado).
* **`mostrar leds`**: Permite criar desenhos personalizados acendendo LEDs específicos na grade 5x5.
* **`pausa (ms)`**: Faz o programa esperar um tempo (`1000 ms` = `1 segundo`).
* **`limpar tela`**: Apaga todos os LEDs acesos.

<img src="imagens/gaveta básica.jpeg" alt="Gaveta Básica" width="240">

### 🩷 Entrada (Botões e Sensores)
* **`no botão [A] pressionado`**: Executa quando o botão A, B ou A+B é apertado.
* **`em [agitar]`**: Executa quando a placa é sacudida ou inclinada.
* **`temperatura (°C)`**: Lê a temperatura ambiente atual.
* **`nível de luz`**: Mede a claridade do ambiente (`0` a `255`).
* **`nível de som`**: Mede o barulho captado pelo microfone (`0` a `255`, versão V2).

<img src="imagens/gaveta entrada.jpeg" alt="Gaveta Entrada" width="240">

### 🔴 Música (Sons e Melodias)
* **`tocar melodia`**: Toca uma música curta ou efeito pronto (vitória, erro, alerta).
* **`tocar tom`**: Toca uma nota musical específica pela duração escolhida.
* **`iniciar som`**: Reproduz efeitos expressivos como risada ou sirene (versão V2).

<img src="imagens/gaveta música.jpeg" alt="Gaveta Música" width="240">

### 🟣 LED (Controle Ponto a Ponto)
* **`plotar x y`**: Acende um único LED na coluna `x` e linha `y` (`0` a `4`).
* **`desplotar x y`**: Apaga um único LED na coordenada escolhida.
* **`ajustar brilho`**: Controla a intensidade da luz dos LEDs (`0` a `255`).
  
<img src="imagens/gaveta LED.jpeg" alt="Gaveta LED" width="240">

### 🌸 Rádio (Comunicação sem Fio)
* **`rádio definir grupo`**: Coloca as placas no mesmo canal (`0` a `255`) para conversarem.
* **`rádio enviar número`**: Envia um número sem fio para outros micro:bits do grupo.
* **`ao receber número`**: Executa uma ação quando recebe um número de outra placa.

<img src="imagens/gaveta radio.jpeg" alt="Gaveta Rádio" width="240">

### 🟢 Laços / Loops (Repetições)
* **`repita [4] vezes`**: Repete os blocos internos exatamente o número de vezes definido.
* **`enquanto ... faça`**: Repete os blocos enquanto uma condição continuar verdadeira.

<img src="imagens/gaveta laços.jpeg" alt="Gaveta Repetições" width="240">

### 🔷 Lógica (Decisões e Comparações)
* **`se ... então`**: Executa uma ação apenas se o teste for verdadeiro.
* **`se ... então ... senão`**: Escolhe entre dois caminhos (um se for verdadeiro, outro se for falso).
* **`=` / `>` / `<`**: Compara valores (igual, maior que, menor que).
* **`e` / `ou`**: Combina duas condições no mesmo teste.

<img src="imagens/gaveta lógica.jpeg" alt="Gaveta Lógica" width="240">

### 🔴 Variáveis (Memória do Programa)
* **`definir [variável] para [0]`**: Guarda um valor fixo na variável (ex: zerar placar).
* **`alterar [variável] por [1]`**: Soma (`+1`) ou subtrai (`-1`) ao valor atual da variável.
* **`[variável]`**: Bloco oval que entrega o número guardado na memória.

<img src="imagens/gaveta variável.jpeg" alt="Gaveta Variável" width="240">

### 🟪 Matemática (Cálculos e Sorteios)
* **`+` / `-` / `×` / `÷`**: Realiza operações matemáticas básicas.
* **`escolher aleatório [1] até [6]`**: Sorteia um número dentro do intervalo escolhido.

<img src="imagens/gaveta matemática.jpeg" alt="Gaveta Matemática" width="240">

---

## 🎯 Quiz Rápido 

Observe os códigos em blocos na pasta `/imagens` e tente prever o que o micro:bit vai fazer!

### 1. Eventos (`ao iniciar` vs `sempre`)
Desafio 1
> **Código:** `ao iniciar` mostra `"OI"` $\rightarrow$ `sempre` alterna entre coração grande e coração pequeno.

<img src="imagens/desafio 1.jpeg" alt="desafio 1" width="240">

**O que acontece ao ligar o micro:bit?**
* A) Aparece apenas um coração piscando sem parar.
* B) Aparece a palavra `"OI"` uma vez e depois o coração fica pulsando para sempre.
* C) A palavra `"OI"` e o coração ficam se repetindo juntos para sempre.

<details>
<summary><b>👀 Ver Resposta</b></summary>
<br>
✅ <b>Resposta: B</b> — O bloco <code>ao iniciar</code> roda apenas uma vez no começo; depois disso, apenas o bloco <code>sempre</code> continua repetindo.
</details>

---

### 2. Variáveis e Contadores
Desafio 2
> **Código:** `ao iniciar` define `pontos` para `0`. `no botão A pressionado` altera `pontos` por `1` e mostra o número `pontos`.

<img src="imagens/desafio 2.jpeg" alt="desafio 2" width="300">


**Se alguém apertar o Botão A 4 vezes seguidas, o que aparece na tela?**
* A) O número `4`
* B) O número `1`
* C) O número `0`

<details>
<summary><b>👀 Ver Resposta</b></summary>
<br>
✅ <b>Resposta: A</b> — A variável começa em <code>0</code> e soma <code>+1</code> a cada clique (1, 2, 3, 4).
</details>

---

### 3. Sorteio e Condicional (`se...então...senão`)
Desafio 3
> **Código:** `em agitar` define `moeda` para `escolher aleatório 1 até 2`. `se moeda = 1 então` mostra `"CARA"`, `senão` mostra `"COROA"`.

<img src="imagens/desafio 3.jpeg" alt="desafio 3" width="400">

**Se agitarmos a placa e o número sorteado for `2`, o que aparece na tela?**
* A) `"CARA"`
* B) `"COROA"`
* C) O número `2`

<details>
<summary><b>👀 Ver Resposta</b></summary>
<br>
✅ <b>Resposta: B</b> — Como <code>moeda = 1</code> é falso, o programa pula o bloco <code>então</code> e executa o <code>senão</code>.
</details>

---

### 4. O Cofre Secreto
Desafio 4
> **Código:** `ao iniciar` define `cliques` para `0`. `no botão A` altera `cliques` por `1`. `no botão B`: `se cliques = 5 então` mostra ícone Check (✅), `senão` mostra ícone X (❌) e define `cliques` para `0`.

<img src="imagens/desafio 4.jpeg" alt="desafio 4" width="500">

**Uma professora aperta o Botão A 3 vezes e depois aperta o Botão B. O que acontece?**
* A) O cofre abre (✅).
* B) Aparece um X (❌) e a contagem volta para `0`.
* C) Aparece o número `3` na tela.

<details>
<summary><b>👀 Ver Resposta</b></summary>
<br>
✅ <b>Resposta: B</b> — A senha exige 5 cliques. Como havia apenas 3, a condição deu falso, exibiu o erro e zerou a tentativa.
</details>
