# AETHERIA

RPG de mineração e sobrevivência em pixel art, estilo Terraria. Jogo HTML5 empacotado em APK com Capacitor.

## Como gerar o APK (GitHub)

1. Crie um repositório no GitHub e envie todos os arquivos desta pasta (incluindo `.github/workflows/build-apk.yml`).
2. Abra a aba **Actions** e rode **Build APK** (ou faça um push na branch `main`).
3. Ao terminar, baixe o artefato **aetheria-apk** (`app-debug.apk`) e instale no celular.

## Controles

- Setas na tela: andar nas 4 direções (visão de cima).
- Tocar num bloco (até 5 blocos de distância): minerar (segure).
- Tocar num espaço vazio com um bloco selecionado: construir.
- Espada selecionada: tocar ataca. Tocar num monstro ataca com a melhor espada.
- Barra superior: escolher item. Botão Mochila: inventário e fabricação.
- Ferramentas exigem **bancada** por perto.

## Progressão

Madeira → bancada → picareta/espada → pedra → carvão → ferro → ouro.
Craft 3 Lentes (dropadas por Olhos voadores à noite) → **Olho Suspeito** → use para invocar o chefe.

## Testar no navegador

Abra `index.html` (teclado: WASD ou setas para andar, 1-8 itens, E mochila, mouse para minerar).

## Mapa

Biomas (planície, floresta, deserto, montanha) com bordas orgânicas, árvores em aglomerados sem grade, borda de montanha irregular, árvores garantidas perto do início. Mundos antigos salvos continuam funcionando; o novo gerador vale para jogos novos.

## Mobs

Poucos mobs hostis por vez. Zumbi, Olho voador e Morcego só aparecem à noite. Slimes são pacíficos (só pulam por aí) e só atacam depois de levarem dano do jogador.


## Direção de arte AETHERIA v2

Conjunto de texturas pixel art autorais geradas no próprio jogo: solo musgoso em variações, rocha geológica, minério com veios luminosos, casca de árvore, copas orgânicas, areia ondulada, pedra profunda, bancada detalhada e criaturas com paleta arcana. O aventureiro usa manto verde-petróleo e lenço dourado. Esta atualização mantém os IDs de blocos, itens, mundo salvo e identificador Android.


Personagem: o jogador usa a folha de sprites 4x4 (frente, costas, esquerda, direita) embutida em index.html (PSHEET).

Monstros: Slimes (verde e azul/roxo), Zumbi, Olho voador, Morcego e o Olho Maligno (2 fases) usam a folha de sprites embutida em index.html (MOBSHEET / MOBR). Se a imagem não carregar, o jogo volta para os desenhos antigos gerados por código.

Itens: os ícones (terra, pedra, madeira, minérios, tábua, tocha, areia, bancada, gosma, lente, barras, picaretas, espadas, armaduras, Olho Suspeito e poção) vêm da folha ITEMSHEET embutida em index.html. Os blocos no mundo continuam com as texturas de antes.

Mundo: grama, terra, pedra, areia, pedra profunda, tábuas, minérios (carvão, ferro, ouro), troncos, copas das árvores, tocha (chama turquesa) e bancada usam a folha TILESHEET embutida em index.html. Se a imagem não carregar, o jogo usa as texturas geradas por código.

Tela de carregamento: aparece ao abrir o jogo e ao tocar em Novo mundo / Continuar (barra de progresso e dicas).

Mapa: minimapa no canto superior esquerdo (toque nele ou aperte M para abrir o mapa completo). O mapa começa escondido e vai sendo revelado conforme você explora; a exploração fica salva junto com o mundo. O Olho Maligno aparece em vermelho quando está ativo.
