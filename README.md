# 🍄 Mario Jump — Jogo em JavaScript

Jogo simples inspirado no universo do **Mario**, desenvolvido com **HTML, CSS e JavaScript**, onde o jogador deve pular os obstáculos no momento certo para não colidir com o cano.

O projeto foi criado com fins **educacionais**, praticando lógica de programação, animações com CSS e manipulação do DOM.

---

## 🎮 Como Funciona o Jogo

- O personagem **Mario** corre automaticamente
- Um **cano** se move da direita para a esquerda
- O jogador deve **pressionar qualquer tecla** para pular
- Se o Mario encostar no cano, o jogo é finalizado (Game Over)

---

## 🛠 Tecnologias Utilizadas

- **HTML5**
- **CSS3**
- **JavaScript (Vanilla JS)**

---

## 📄 Descrição dos Arquivos

### `index.html`
- Estrutura principal do jogo
- Contém a área do jogo (`game-board`)
- Renderiza os elementos:
  - Mario
  - Cano
  - Nuvens
- Importa o CSS e o JavaScript

---

### `style.css`
- Responsável pelo visual do jogo
- Define:
  - Cenário (céu e chão)
  - Animações do Mario, cano e nuvens
- Utiliza `@keyframes` para:
  - Pulo do Mario
  - Movimento do cano
  - Movimento das nuvens

---

### `script.js`
- Controla a lógica do jogo
- Detecta colisões entre Mario e o cano
- Controla o pulo do personagem
- Finaliza o jogo ao detectar colisão
- Manipula classes CSS dinamicamente
- Usa `setInterval` para verificação contínua

---

## ⌨️ Controles

- **Qualquer tecla** → Mario pula

---

## 🧠 Conceitos Aplicados

- Manipulação do DOM
- Eventos de teclado
- Animações com CSS
- Detecção de colisão
- Intervalos de execução (`setInterval`)
- Lógica condicional
- Organização de arquivos front-end

---

## 📚 Referência

Este projeto foi desenvolvido com base em um tutorial do YouTube do canal:

**Manual do Dev**


