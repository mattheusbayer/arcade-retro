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
categoria e campo de nome do jogador.

**Responsivo:** funciona em celular (retrato e paisagem), tablet, computador
e TV — o palco escala sem distorcer nem cortar, os botões de toque são
grandes, não há rolagem acidental durante o jogo e há botão de tela cheia
(quando o navegador permite), pausa automática ao trocar de aba e atalhos
(Esc volta, P pausa, M som, F tela cheia).

A arte é **original e desenhada por código** (canvas/CSS, sem imagem de
internet): sprites detalhados com gradientes e sombras, fundos com parallax,
partículas e explosões, tremida de tela, flash de dano e textos de pontuação
animados. A Navinha Espacial tem 3 tipos de inimigo, tiros inimigos, ondas e
chefão (Nave-Mãe) a cada 3 ondas.

## Ranking global online
O ranking é **global**: nome e pontuação de cada partida vão para um banco
**Supabase** (plano gratuito) e todo mundo, de qualquer celular, compara na
mesma lista — top 10 por jogo e ranking geral (soma do melhor resultado de
cada jogador em cada jogo), com o líder de cada jogo no card da página inicial.

Arquitetura:
- **GitHub Pages** serve a página estática (um único `index.html`).
- **Supabase** guarda as pontuações na tabela `public.pontuacoes`
  (`id, nome, jogo, pontos, criado_em`), acessada pela API REST
  (`/rest/v1/pontuacoes`) com `fetch`.
- A chave usada no navegador é a **anon public**, que é pública por desenho:
  quem protege os dados são as políticas **RLS** da tabela, que liberam só
  `SELECT` e `INSERT` para a role `anon` (ninguém apaga nem altera pontuação
  pela página). A chave `service_role` nunca entra no código.
- **Offline:** a pontuação fica guardada no aparelho (cache + fila de
  pendentes em `localStorage`) e é enviada quando a internet voltar; a página
  avisa discretamente quando está mostrando o ranking salvo localmente.

Limitação honesta: é um arcade casual, sem login — quem mexer no código do
navegador consegue enviar pontuação inventada. O ranking é para brincar e
comparar com amigos, não é à prova de trapaça.

## Tecnologia
Um único `index.html` com HTML, CSS e JavaScript (canvas + DOM) +
Supabase gratuito para o ranking.
Feito por Matheus Bayer com ajuda de IA.
