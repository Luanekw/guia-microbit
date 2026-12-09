# 🚀 Guia Prático: Primeiros Passos com o micro:bit

Material de apoio criado para professoras iniciantes aprenderem lógica de programação em blocos com o **BBC micro:bit** de forma simples, visual e prática.

🌐 **[Acesse aqui a versão interativa com Quiz com pontuação!](https://SEU-USUARIO.github.io/guia-microbit/)** *(substitua pelo seu link do GitHub Pages)*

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

1. **Eventos (Gaveta Básico / Entrada):** Definem **quando** uma ação acontece.
   * `ao iniciar`: Executa apenas **1 vez** quando o micro:bit é ligado.
   * `sempre`: Repete os blocos continuamente em loop enquanto a placa estiver ligada.
   * `no botão A pressionado` / `em agitar`: Executa somente quando a pessoa interage com a placa.
2. **Variáveis (Gaveta Variáveis):** Funcionam como **"caixinhas de memória"** com um nome (ex: `pontos`, `cliques`, `dado`) que guardam um número que pode mudar durante o programa (`definir` ou `alterar`).
3. **Condicionais (Gaveta Lógica):** Permitem que o micro:bit **tome decisões** usando a estrutura **`se ... então ... senão`**.

---

## 🎯 Quiz Rápido (Versão GitHub)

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
