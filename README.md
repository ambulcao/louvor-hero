# Louvor Hero

Jogo de ritmo gospel no estilo Guitar Hero, feito em Three.js. Funciona no navegador do PC e instala como app no Android e no iPhone (PWA), de graça e sem loja.

## Jogar

- **PC:** teclas A S D F G para as notas, Espaço para o Poder da Unção, Esc para pausar.
- **Celular:** jogue com o celular deitado e toque direto nos botões coloridos da pista. O botão dourado à direita ativa o Poder da Unção.
- **Suas músicas:** toque em "Adicionar música" e escolha um MP3, WAV, OGG ou M4A. O jogo analisa a música, tira a voz, monta as notas e mostra o nível. Tudo fica salvo no aparelho, nada é enviado.

## Instalar no celular

- **Android (Chrome):** abra o link do jogo e toque em "Instalar o app no celular" no menu, ou no menu do Chrome em "Instalar app".
- **iPhone (Safari):** abra o link do jogo, toque em Compartilhar e depois em "Adicionar à Tela de Início".

Depois de instalado, o jogo abre em tela cheia e funciona sem internet.

## Publicar de graça no GitHub Pages

1. Crie um repositório público e envie todos os arquivos desta pasta.
2. No repositório, abra **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
3. Em um ou dois minutos o jogo fica em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Arquivos

- `index.html`: o jogo inteiro (cena 3D, áudio, análise de música, interface).
- `manifest.webmanifest` e `icons/`: dados para instalar como app.
- `sw.js`: guarda o jogo no aparelho para funcionar sem internet.
- `lib/`: Three.js r128 e efeitos (bloom, FXAA, vinheta).

## Desenvolver no Cursor (testar antes de publicar)

1. Clone o repositório e abra a pasta no Cursor.
2. Rode um servidor local na pasta: `npx serve .` ou `python3 -m http.server 8080`.
3. Abra `http://localhost:8080/` no navegador. Edite o `index.html`, salve e recarregue para ver.
4. Para testar no celular, deixe o celular no mesmo Wi-Fi e abra `http://IP-DO-PC:8080/`.
5. Para ver as músicas publicadas no teste local, abra com `?remote` no fim do endereço.
6. Quando estiver bom: `git add`, `git commit` e `git push`. O GitHub Pages atualiza o site em 1 a 2 minutos.

Fora do github.io o app não instala a cópia offline, então o teste local sempre mostra a versão mais nova.
