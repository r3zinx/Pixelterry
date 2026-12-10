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

Biomas (planície, floresta, deserto, montanha) com bordas orgânicas, árvores em aglomerados sem grade, borda de montanha irregular, árvores garantidas perto do início e 8 cabanas/ruínas com bancada, tochas e minério. Mundos antigos salvos continuam funcionando; o novo gerador vale para jogos novos.

## Mobs

Poucos mobs hostis por vez. Zumbi, Olho voador e Morcego só aparecem à noite. Slimes são pacíficos (só pulam por aí) e só atacam depois de levarem dano do jogador.


## Direção de arte AETHERIA v2

Conjunto de texturas pixel art autorais geradas no próprio jogo: solo musgoso em variações, rocha geológica, minério com veios luminosos, casca de árvore, copas orgânicas, areia ondulada, pedra profunda, bancada detalhada e criaturas com paleta arcana. O aventureiro usa manto verde-petróleo e lenço dourado. Esta atualização mantém os IDs de blocos, itens, mundo salvo e identificador Android.
