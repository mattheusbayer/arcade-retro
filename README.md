# Arcade do Bayer — plataforma de jogos retrô

16 jogos retrô **originais** estilo arcade clássico, grátis, direto no navegador
(computador e celular, com controles touch). Sem baixar nada, sem imagens
externas, sem jogo/personagem/marca de terceiros.

**Jogar:** https://mattheusbayer.github.io/arcade-retro/

## Jogos
Snake Neon · Pong IA · Tijolinhos · Navinha Espacial · Flappy Robô ·
Blocos em Queda · Asteroides · Corrida Infinita · Come-Pontos ·
Sapinho Atravessa · Tiro ao Alvo · Desliza 2048 · Memória Robótica ·
Velha contra IA · Campo Minado · Genius de Cores

Cada jogo tem tela de início, pontuação, recorde salvo no navegador
(localStorage), pausa, reiniciar, som via WebAudio com botão mudo e
controles de teclado + touch. A página inicial tem busca, filtro por
categoria, campo de nome do jogador e ranking dos jogadores (top 10 por
jogo e ranking geral, com nome, pontos e data).

Por enquanto o ranking é **deste aparelho** (localStorage): compara quem
jogou no mesmo navegador. A camada de pontuações (`RankingStore`) é única
e isolada, pronta para trocar por um backend gratuito (ex.:
Supabase/Firebase) e virar ranking online global entre celulares.

## Tecnologia
Um único `index.html` com HTML, CSS e JavaScript (canvas + DOM).
Feito por Matheus Bayer com ajuda de IA.
