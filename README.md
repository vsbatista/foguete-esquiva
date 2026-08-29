# 🚀 Foguete Esquiva

Meu primeiro jogo! Feito com HTML, CSS e JavaScript.

**👉 [JOGAR AGORA](https://raw.githack.com/vsbatista/foguete-esquiva/main/index.html)**

(link oficial, depois que o GitHub Pages estiver ligado: https://vsbatista.github.io/foguete-esquiva/)

## Como jogar

Arraste o dedo na tela para mover o foguete.

- 🪨 Desvie dos **asteroides**
- ⭐ Pegue as **estrelas** para ganhar 25 pontos
- ♥♥♥ Você tem **3 vidas**
- O jogo fica mais difícil conforme o tempo passa
- Seu recorde fica salvo no aparelho

Funciona no celular (com o dedo) e no computador (com o mouse).

## Como isso foi feito

Está tudo dentro de um arquivo só: `index.html`. Dentro dele tem três partes:

| Parte | O que faz |
|---|---|
| `<style>` | As cores, os botões e o marcador de pontos |
| `<canvas>` | A "folha de desenho" onde o jogo aparece |
| `<script>` | O JavaScript: o cérebro do jogo |

O JavaScript está dividido em 10 seções comentadas. As principais ideias:

- **Loop principal** — `requestAnimationFrame` chama a função `loop` umas 60 vezes por segundo. Cada chamada dessas é um quadro, como num desenho animado.
- **Delta time (`dt`)** — quantos segundos passaram desde o último quadro. Multiplicar as velocidades por `dt` faz o jogo rodar na mesma velocidade em qualquer celular, seja ele rápido ou lento.
- **Colisão de círculos** — para saber se o foguete bateu, medimos a distância entre o centro dele e o centro do asteroide. Se a distância for menor que a soma dos raios, bateu.
- **Partículas** — cada faísca é um pontinho com posição, velocidade e "vida". A vida vai diminuindo até a faísca desaparecer.

## Quero mexer nele

Umas coisas fáceis de mudar no `index.html`:

- `vidas = 3` → começar com mais ou menos vidas
- `pontos += 25` → quanto vale cada estrela
- `nivelDificuldade()` → o quão rápido o jogo fica difícil
- As cores, em `#ff6b6b` (asas), `#ffe066` (estrelas), `#4de3ff` (janela)

## Feito por

Bernardo, com a ajuda do Kiro.
