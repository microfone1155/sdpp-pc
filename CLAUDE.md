# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projeto

"Montagem do PC": uma página única (`index.html`) para listar as peças de um PC (GPU, CPU, placa-mãe, RAM, SSD, fonte) com nome, link, quantidade e preço. Mostra o total e exporta em JPEG, PDF, TXT e JSON. Tudo (HTML, CSS e JS) fica em `index.html`, sem dependências, build, lint nem testes. A interface, os textos e os comentários do código são em português (pt-BR), e o usuário conversa em português.

Remoto: `https://github.com/microfone1155/sdpp-pc.git` (branch `main`). O usuário às vezes faz os commits sozinho: confira o `git status` antes de dizer o que já foi enviado, e não dê push sem pedir.

## Rodar e verificar

- Para ver o site, abra `index.html` direto no navegador (`file://`). Não precisa de servidor.
- Para checar a sintaxe do JS: `sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > /tmp/x.js && node --check /tmp/x.js`
- Para verificar o visual, use o Chrome headless (`C:/Program Files/Google/Chrome/Application/chrome.exe --headless=new --screenshot=... --window-size=W,H --virtual-time-budget=4000`) com `--force-prefers-reduced-motion`, para pular as animações de entrada. Cuidados:
  - O headless não fica mais estreito que ~500px. Para testar o layout de celular (breakpoint de 760px), carregue a página dentro de um `<iframe>` de 360 ou 375px numa página de teste.
  - Dentro do iframe as animações CSS ficam congeladas. Chame `doc.getAnimations().forEach(a => { try { a.finish() } catch {} })` antes do print.
  - O Chrome headless não mostra PDFs. Verifique o PDF pela estrutura do arquivo (xref, `/Length`, comandos `Tj`).
  - Para testar downloads, sobrescreva `URL.createObjectURL` e `HTMLAnchorElement.prototype.click` para capturar o Blob. Para testar o importar, use `DataTransfer` no `#jsonFile`.

## Arquitetura (`<script>` em `index.html`)

- **Estado**: `PARTS` (lista fixa de `{id, label}`) e `data`, um objeto `{ [partId]: { name, link, price, qty } }` com tudo em string. O preço fica no formato pt-BR (`"1.234,56"`). O estado é salvo no `localStorage` na chave `montagem-pc-v1`. Se mudar esse formato, troque a chave ou faça uma migração.
- **Fluxo**: os inputs gravam em `data` e chamam `save()` e depois `update()`. `update()` é a única função que sincroniza a tela: classe `.filled` nas linhas, botão de link, subtotal, barra de progresso, contador, total animado e a festa ao completar as 6 peças. `lastFilled === null` marca a primeira renderização, quando as animações de "mudou" não devem tocar.
- **Preços**: `parsePrice()` aceita vários formatos (`1.234,56`, `1234.56`, `R$ 1.234`). Use `qtyOf(id)` para ler a quantidade (mínimo 1) e `lineTotal`/`total()` para os valores. `rows()` monta os dados que todas as exportações usam.
- **Ciclo de animação das linhas**: as linhas entram com a animação `rise` (fill `forwards`). No `animationend` ganham a classe `.in`, que fixa `opacity: 1` e `animation: none`. Só a partir daí podem receber outras animações (`.flash`, `.out`) sem voltarem a ficar invisíveis. Use `replay(el, cls)` para reiniciar uma animação de classe. O Limpar e o Importar trocam os valores dos inputs na metade da animação `.out`, quando a linha está invisível (cerca de 300ms).
- **Exportações**:
  - **JPEG**: desenhado num `<canvas>` à mão.
  - **PDF**: escrito à mão, PDF 1.4 com Helvetica/Helvetica-Bold em `WinAnsiEncoding`. Todo texto passa por `toWin()`/`pdfStr()`, porque o arquivo é montado como string de bytes e os offsets do xref dependem de 1 caractere = 1 byte. A largura do texto é medida com o canvas em Arial, que tem as mesmas medidas da Helvetica. Os links clicáveis são anotações `/Link`.
  - **TXT**: CRLF com BOM UTF-8, para o Bloco de Notas mostrar os acentos.
  - **JSON**: `{ app, versao, exportadoEm, pecas: [{id, peca, nome, link, quantidade, precoUnitario, subtotal}], total }`. O importar aceita esse formato ou o formato bruto do `localStorage`.
- **Visual**: o céu (estrelas, estrela cadente, parallax da lua e das auroras) é desenhado no canvas `#sky`. Os confetes usam um canvas separado, `#fx`, que só anima enquanto há partículas. Os botões com a classe `.glass` têm o efeito de vidro, com um brilho que segue o mouse pelas variáveis `--gx`/`--gy`. Todo efeito novo deve respeitar `prefers-reduced-motion`: a variável `reduceMotion` no JS e o bloco `@media` no fim do CSS.

## Layout de celular (≤ 760px)

- Os botões TXT, PDF, JSON, Importar e Limpar ficam dentro de `.extra`. No computador, `.extra { display: contents }` deixa os botões em linha. No celular, `.extra` vira um menu de vidro com `position: absolute` dentro do `.footer` fixo, aberto pelo `#more` (⋯), que liga a classe `body.sheet`. Os botões existem uma vez só no HTML, então os eventos servem para os dois layouts.
- O `.wrap` tem `z-index: 1` e cria um contexto de empilhamento. Por isso o `.scrim` precisa ficar **dentro** do `.wrap`, antes do `.footer`, para cobrir as peças sem cobrir a barra.
- A animação de entrada do footer no celular usa fill `backwards`, não `both`, para que a classe `body.typing` (barra escondida enquanto um input tem foco) consiga mover o footer com `transform`.
- Os inputs precisam ter `font-size` de pelo menos 16px no celular, para o iOS não dar zoom. O Enter (com `enterkeyhint`) pula para o próximo input.
