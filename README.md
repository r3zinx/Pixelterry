# Terra Pixel

RPG de mineração e sobrevivência em pixel art, estilo Terraria. Jogo HTML5 empacotado em APK com Capacitor.

## Como gerar o APK (GitHub)

1. Crie um repositório no GitHub e envie todos os arquivos desta pasta (incluindo `.github/workflows/build-apk.yml`).
2. Abra a aba **Actions** e rode **Build APK** (ou faça um push na branch `main`).
3. Ao terminar, baixe o artefato **terra-pixel-apk** (`app-debug.apk`) e instale no celular.

## Controles

- Setas na tela: andar; botão ▲: pular.
- Tocar num bloco (até 5 blocos de distância): minerar (segure).
- Tocar num espaço vazio com um bloco selecionado: construir.
- Espada selecionada: tocar ataca. Tocar num monstro ataca com a melhor espada.
- Barra superior: escolher item. Botão Mochila: inventário e fabricação.
- Ferramentas exigem **bancada** por perto.

## Progressão

Madeira → bancada → picareta/espada → pedra → carvão → ferro → ouro.
Craft 3 Lentes (dropadas por Olhos voadores à noite) → **Olho Suspeito** → use para invocar o chefe.

## Testar no navegador

Abra `index.html` (teclado: A/D andar, W/Espaço pular, 1-8 itens, E mochila, mouse para minerar).
