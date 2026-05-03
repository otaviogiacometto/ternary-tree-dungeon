# 🏰 UFG Dungeon — Labirinto da Decisão

Primeiro Exercício-Programa da disciplina **Algoritmos e Estrutura de Dados 2 (AED2)**  
Universidade Federal de Goiás – Instituto de Informática

---

## 📖 Sobre o Projeto

Jogo de dungeon em C onde o jogador percorre um labirinto gerado dinamicamente como uma **árvore ternária**, enfrenta monstros em cada andar e busca derrotar o Minotauro escondido em um dos nós folha.

A cada execução o labirinto é gerado aleatoriamente, garantindo uma experiência única a cada partida.

---

## 🚀 Como Compilar e Executar

```bash
gcc Tarvore.c Menus.c main.c -o labirinto
./labirinto
```

---

## 🎮 Gameplay

- Em cada andar você pode escolher até **3 rotas** (esquerda, frente, direita) ou retornar
- Ao encontrar um inimigo, você pode **lutar ou recuar**
- Se sua vida chegar a zero, o jogo termina
- O objetivo é encontrar e derrotar o **Minotauro**, escondido em um nó folha

---

## 👾 Inimigos

| Monstro | HP | ATK | DEF | Aparece em |
|---|---|---|---|---|
| Rato | 2 | 3 | 3 | Andares iniciais |
| Esqueleto | 3 | 4 | 6 | Andares intermediários |
| Bird | 4 | 6 | 7 | Andares profundos |
| Minotauro | 5 | 8 | 9 | Nó folha (boss) |

---

## 🌳 Estrutura de Dados

O labirinto é implementado como uma **árvore ternária** com 45 nós (`ROOMS = 45`), gerada aleatoriamente a cada partida. Cada nó armazena:
- Número do andar
- Inimigo presente
- Ponteiros para pai, filho esquerdo, meio e direito

O programa também gera um arquivo `tree.dot` ao final de cada partida para visualização gráfica da árvore.

---

## 🗺️ Visualização da Árvore

Para gerar uma imagem da árvore de decisão, instale o Graphviz e rode:

```bash
sudo apt install graphviz
dot -Tpng tree.dot -o tree.png
```

![Exemplo de árvore gerada](tree.png)

---

## 🗂️ Estrutura do Repositório

```
.
├── main.c        # Loop principal e geração do arquivo DOT
├── Tarvore.c     # Árvore ternária, monstros, herói, combate e mapa
├── Tarvore.h     # Definição das structs e protótipos
├── Menus.c       # Menus, arte ASCII dos inimigos e interface
├── Menus.h       # Protótipos dos menus
├── tree.dot      # Arquivo DOT gerado após cada partida
├── tree.png      # Visualização gráfica da árvore
└── README.md
```

---

## 👤 Autor

**Otávio Martins**  
Instituto de Informática – Universidade Federal de Goiás
