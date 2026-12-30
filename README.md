# Pombo sem dó

Jogo arcade em pixel art, no estilo 16 bits. Você controla um pombo e precisa sujar o máximo de pessoas e carros para passar de fase.

**Jogar:** https://marcomcruzz.github.io/pombo-sem-do/

Funciona no navegador, no computador e no celular, sem instalar nada.

## Controles

| Ação | Computador | Celular |
|---|---|---|
| Voar | Setas ou WASD | Direcional na tela |
| Soltar | Espaço | Botão "Soltar" |
| Especial | E ou X | Botão "Especial" |
| Pausar | P ou Esc | Botão "Pausa" |
| Som | M | Botão "Som" |

Pipoca e pizza na calçada recarregam a munição. Acertos seguidos aumentam o combo até x5.

## Especial

Cada acerto enche a barra de especial. Quando ela chega a 100%, você pode soltar uma rajada em todas as direções. A rajada não gasta munição, não quebra o combo e atravessa guarda-chuvas. Os acertos dela não multiplicam pelo combo nem recarregam a barra.

## Fases

| Fase | Cenário | Meta de pontos |
|---|---|---|
| 1 | Centro | 600 |
| 2 | Praia | 800 |
| 3 | Parque | 1.000 |
| Chefão | Zé da Rede | 10 acertos na cabeça |
| 4 | Bairro neon | 1.200 |
| 5 | Cidade histórica | 1.400 |
| 6 | Vila de Natal | 1.700 |
| Chefão | Caçador do Gelo | 10 acertos na cabeça |
| 7 | Velho Oeste | 2.000 |
| 8 | Vila assombrada | 2.300 |
| 9 | Cidade do futuro | 2.600 |
| Chefão | Professor Gaiola | 10 acertos na cabeça |

Depois da fase 9, os cenários recomeçam com metas maiores e chefões mais fortes.

## Predadores

| Predador | Pontos se você acertar | Tempo perdido se ele te pegar |
|---|---|---|
| Gavião | 300 | 5 segundos |
| Coruja | 150 | 4 segundos |
| Gato de rua | 75 | 3 segundos |

## Módulo Fuga

O Barão Biruta caça pombos de avião. O pombo voa sozinho para a frente, e você desvia até o fim de cada um dos 9 cenários. Uma abertura animada apresenta o vilão (dá para pular).

- **Obstáculo:** bater reduz a velocidade e o avião se aproxima.
- **Armadilhas:** redes e gaiolas prendem o pombo e atrasam ainda mais.
- **Turbo:** 10 desvios seguidos sem bater soltam um "PUM!", que acelera o pombo e atravessa obstáculos.
- **Fim de jogo:** quando a distância do avião chega a zero.

Cada cenário concluído libera o próximo. A dificuldade sobe aos poucos, e a sequência de desvios continua valendo de um cenário para o outro.

## Como rodar

Abra o `index.html` no navegador. O jogo inteiro está nesse arquivo, sem dependências para instalar. A fonte das letras vem do Google Fonts.

O recorde e o progresso ficam salvos no aparelho de cada jogador.
