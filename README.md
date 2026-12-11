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
- Barra superior: escolher item. Botão Mochila: inventário (40 espaços) e fabricação por categorias; toque num item para ver os ingredientes e use Criar.
- Na mochila só dá para criar o básico: Tábua, Tocha e Bancada. Os outros itens aparecem quando você está perto de uma **bancada**.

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

## HUD v3 (controles táteis)

- Botões de ação (espada e poção) agora ficam em arco ao lado do analógico da mira, fora da área de toque dele (antes a poção ficava "embaixo" do analógico e não respondia direito). Botões têm prioridade sobre os analógicos no toque.
- Painel de status com moldura (vida, HP, dia/noite com ícone de sol/lua, defesa com ícone de escudo), hotbar com moldura, números dos slots e nome do item selecionado.
- Botão de poção mostra a quantidade e fica cinza quando acaba; os dois botões mostram o tempo de recarga.
- Mira: zona morta + curva de resposta + suavização, relativa ao jogador. Para ajustar a sensibilidade, edite as constantes `AIM_RANGE`, `AIM_DEAD`, `AIM_CURVE` e `AIM_SMOOTH` no começo do `index.html`.
- Respeita áreas seguras (notch / barra de gestos) quando o aparelho informa.

## Modo construir

- Botão de martelo (ao lado da espada) ou tecla **B** liga/desliga. Ao ligar, o jogo seleciona o primeiro bloco da barra.
- Com o modo ligado, a mira (analógico direito ou toque) mostra uma pré-visualização do bloco: **verde** = pode colocar, **vermelha** = fora do alcance ou ocupado.
- Espaço vazio: coloca o bloco selecionado (segure e arraste para fazer paredes e pontes). Bloco existente: quebra com a melhor picareta, sem precisar trocar de item.
- O bloco recém-colocado só pode ser quebrado depois que a mira sair dele (evita colocar e desfazer sem querer).
- A espada e itens de uso (poção etc.) ficam desativados na mira enquanto constrói; o botão da espada continua funcionando.

## Casas e blocos de construção

Todos se fabricam na **bancada** (Mochila → Fabricação):

| Item | Receita | Observação |
|---|---|---|
| Piso de Madeira x4 | 2 Tábuas | Rente ao chão, dá para andar por cima |
| Parede de Madeira x4 | 3 Tábuas | Bloco sólido |
| Parede de Pedra x4 | 4 Pedras | Bloco sólido |
| Porta de Madeira | 6 Tábuas | Abre sozinha quando você chega perto e fecha quando você sai |

Blocos, tochas e a bancada podem ser colocados em cima do piso.

Blocos novos podem ser quebrados com a picareta e voltam para a mochila. Portas abertas em jogos salvos voltam a fechar ao carregar.

## Atualização: sem manchas de pedra/minério na superfície

As manchas gigantes de pedra com minério (e o chão escuro de caverna) foram removidas da superfície. Pedra, carvão, ferro e ouro agora vêm das **rochas soltas**, das **montanhas das pontas do mapa** e das **cavernas**. Vale só para jogos novos (mundos salvos continuam como estavam).

## Atualização de exploração subterrânea
- Baús de tesouro aparecem em câmaras afastadas da entrada; ao se aproximar, o baú é aberto e concede barras de ouro, poções e, às vezes, ossos antigos.
- Esqueletos foram adicionados à população das cavernas, com comportamento de perseguição, vida e dano próprios.
- Veios de Cristal Arcano aparecem em regiões mais profundas e podem ser minerados; esqueletos também têm uma pequena chance de deixar cristais.
- Os novos blocos e itens são armazenados no mesmo sistema de save do mundo.
