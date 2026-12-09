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

---

## 🧩 Conceitos Fundamentais no MakeCode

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

### 🟠 Música (Sons e Melodias)
* **`tocar melodia`**: Toca uma música curta ou efeito pronto (vitória, erro, alerta).
* **`tocar tom`**: Toca uma nota musical específica pela duração escolhida.
* **`iniciar som`**: Reproduz efeitos expressivos como risada ou sirene (versão V2).

<img src="imagens/gaveta música.jpeg" alt="Gaveta Música" width="240">

### 🟣 LED (Controle Ponto a Ponto)
* **`plotar x y`**: Acende um único LED na coluna `x` e linha `y` (`0` a `4`).
* **`desplotar x y`**: Apaga um único LED na coordenada escolhida.
* **`ajustar brilho`**: Controla a intensidade da luz dos LEDs (`0` a `255`).
* 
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
![Desafio 1](imagens/quiz-01.png)
> **Código:** `ao iniciar` mostra `"OI"` $\rightarrow$ `sempre` alterna entre coração grande e coração pequeno.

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
![Desafio 2](imagens/quiz-02.png)
> **Código:** `ao iniciar` define `pontos` para `0`. `no botão A pressionado` altera `pontos` por `1` e mostra o número `pontos`.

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
![Desafio 3](imagens/quiz-03.png)
> **Código:** `em agitar` define `moeda` para `escolher aleatório 1 até 2`. `se moeda = 1 então` mostra `"CARA"`, `senão` mostra `"COROA"`.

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
![Desafio 4](imagens/quiz-04.png)
> **Código:** `ao iniciar` define `cliques` para `0`. `no botão A` altera `cliques` por `1`. `no botão B`: `se cliques = 5 então` mostra ícone Check (✅), `senão` mostra ícone X (❌) e define `cliques` para `0`.

**Uma professora aperta o Botão A 3 vezes e depois aperta o Botão B. O que acontece?**
* A) O cofre abre (✅).
* B) Aparece um X (❌) e a contagem volta para `0`.
* C) Aparece o número `3` na tela.

<details>
<summary><b>👀 Ver Resposta</b></summary>
<br>
✅ <b>Resposta: B</b> — A senha exige 5 cliques. Como havia apenas 3, a condição deu falso, exibiu o erro e zerou a tentativa.
</details>
