# Guia do projeto — Prado Energy

(O mesmo conteúdo está em `CLAUDE.md`, para o Claude Code, e em `AGENTS.md`, para o Codex, o Cursor ou outro agente. Mudou um, copie para o outro.)

Site da **Prado Energy**, de Toledo-PR: materiais elétricos, energia solar (também para o campo) e ar-condicionado, com orçamento sem compromisso pelo WhatsApp. É a quarta versão do mesmo site (antes vieram a da Kusma Energia Solar, montada sobre o kit "Patch", a da MV4 Energia Solar e a da Soliss Engenharia); a estrutura, os módulos e os nomes das seções no código são os mesmos. Vite sem framework, GSAP com ScrollTrigger, Lenis e fontes livres pelo Fontsource (Anybody, Outfit e, no título do hero, Instrument Serif). A régua é site de premiação: o movimento é o produto, e os tempos, as curvas e as medidas estão acertados. Se algo parece "ok", ainda não está pronto.

**A marca** é a do logo da Prado: "PRADO" em cima e "ENERGY" embaixo, em laranja, letras retas e largas. No site o nome é escrito em código (Anybody 800, largura 150%), com o O em laranja e um sol atrás dele (os raios passam do aro) e "ENERGY" miúdo embaixo, da largura de "PRADO", porque o logo que veio do Instagram tem 150 px. O sol não é do logo da Prado: é o que liga a marca ao mascote, à abertura e ao rodapé.

**O mascote** é um painel solar 3D: moldura branco-prata de alumínio, vidro escuro com a grade das células, luvas e tênis azuis (o azul do ar-condicionado), e o sol laranja nascendo atrás do canto de cima. A imagem dele vem com o vidro apagado e a cara é desenhada por cima, em código, então ele olha o cursor, pisca e sorri. Ele aparece no cartão "1 foto", nos serviços, no orçamento, no rodapé, na fita do topo e no cursor.

**O hero** é claro (off-white e bege, com o amarelo do sol) e a peça principal é a casa: uma casa de dois andares com painéis no telhado, gerada por IA (`fonte/originais/casa-hero.png`, a mesma da versão da Kusma) e recortada pelo `fonte/render/casa-hero.mjs`. Ela não é uma imagem parada: o `src/motion/casa.js` desenha a foto em WebGL (um shader só, sem biblioteca) por cima do `<img>`, com os mapas de `public/media/casa-hero-mapas.png` (profundidade, painéis e janelas, plantas). Daí saem a profundidade que acompanha o mouse e a rolagem, o brilho que varre os painéis, as janelas que acendem uma a uma, as plantas que balançam e a luz que muda de lado. Sem WebGL ou com movimento reduzido fica o `<img>`. O título é a frase de um post da Prado, "Chega de pagar caro na sua luz" ("luz" em serifa). Em volta da casa flutuam quatro peças de interface (`.hud`), cada uma no seu tempo e na sua profundidade (`src/motion/hero.js` + `sections/hero.css`): o ar-condicionado split quente e frio (o anel com o floco no lugar de um número), a conta de luz (um desenho, sem número) com "Energia que cuida do seu bolso", o arco do dia e o orçamento sem compromisso. **Nada de prazo, parcela, preço ou garantia nessas peças.** A entrada é uma sequência do GSAP (`src/motion/abertura.js`). Na rolagem, o passeio pelas peças e depois a cena inteira fecha no cartão da casa no começo das frases (`src/motion/passagem.js`). As cores do hero são só dele (`--h-*` no alto do `sections/hero.css`); o resto do site segue o grafite e o laranja de `styles/tokens.css`. Sobre o hero, a marca e o menu ficam no escuro (`data-claro` no topo).

Depois do hero, a página conta uma história em capítulos (o rótulo `.capitulo` acima de cada título): as frases da Prado (o bento); **Capítulo 1 · O susto do mês** (`susto`: a seção alta com o palco preso, em que a conta de luz cresce, leva o carimbo "Chegou", perde moedas, o sol nasce atrás dela e ela encolhe e fica dourada, com quatro frases que trocam por marco, uma delas a da bandeira vermelha dos posts, e terminam em "Ver como funciona"); **Capítulo 2 · O caminho** ("Como funciona na prática": quatro passos, conta de luz, orçamento, instalação e créditos, que a pessoa escolhe nas abas, nas setas, no teclado ou arrastando o cartão; cada cartão tem a sua arte e o antes e depois vira em ladrilhos; com os quatro vistos, aparece a faixa "Mandar a conta no zap"); **Capítulo 3 · A prova** ("Obra da Prado, foto de verdade": duas fichas, o sistema no campo visto do alto e a limpeza de um ar-condicionado antes e depois, e duas fotos em polaroide); **Capítulo 4 · As frentes** (os serviços em pílulas); **Capítulo 5 · A sua vez** (o orçamento, que monta e digita na prévia a mensagem do WhatsApp; o botão pulsa quando as duas respostas estão marcadas) e o rodapé com o nome que se junta. Uma barra fixa do WhatsApp acompanha a página depois do hero, e um fio laranja no alto da tela (`progresso`) mostra quanto da história já passou, com um ponto por capítulo.

## O que é da Prado e o que não se inventa
Publicado pela Prado no Instagram e usado no site:
- Nome: PRADO ENERGY. Cidade: Toledo-PR (está nos posts, junto com o endereço).
- Instagram: `@pradoenergy` (`https://www.instagram.com/pradoenergy/`).
- WhatsApp: `5545999678492` (`https://wa.me/5545999678492`; na tela, "(45) 99967-8492"), o número que os posts mostram com o ícone do WhatsApp. A bio traz também "(45) 99116-6473" e um link `wa.me/message/…` (que não aceita mensagem pronta, por isso o site usa o número).
- A bio: "Materiais Elétricos ⚡️ Energia Solar ☀️ Ar Condicionado ❄️".
- Dos posts: "Cansado de pagar caro na sua conta de luz?", "Chega de pagar caro na sua luz!", "Energia que cuida do seu bolso", "Plano Safra: transforme o sol em economia pro seu campo" e "Sustentável, econômico e feito pra você!", "Bandeira vermelha continua e sua conta de luz segue subindo!", "Faça seu orçamento"; os kits de painéis e inversor; o ar-condicionado split quente e frio "já instalado"; "Agende sua limpeza" (o ar-condicionado antes e depois); e o agradecimento do Dia do Cliente ("pela confiança e pelo carinho de sempre").
- Fotos de obra: o sistema num telhado de metal no meio do campo, visto de drone; os painéis no solo; o inversor na parede; a limpeza de um ar-condicionado, antes e depois. Sem cidade, potência nem data.

**Não usar**: o endereço (os posts escrevem a rua de dois jeitos, "Leonardo Francisco Nogueira" e "Leonardo Fernando Nogueira"; fica só "Toledo-PR" até confirmarem), tempo de mercado, quantidade de projetos ou de clientes, nome ou rosto de quem aparece nos vídeos, avaliação no Google, depoimento, preço, parcela, financiamento (nem as condições do Plano Safra), prazo, garantia, as marcas dos inversores e dos aparelhos de ar e os números de reajuste e de bandeira que os posts citam da ANEEL. Dado que falta fica `[preencher]` (nunca num título) ou sai da página; nunca se inventa. Os números das versões anteriores (Kusma, MV4, Soliss) não valem aqui.

O resto do texto é explicação que vale para qualquer sistema solar ligado à rede (o painel gera de dia, a sobra vira crédito na conta, o sol abastece o que liga na tomada).

## Arquitetura
- **Uma seção por arquivo.** O `index.html` só tem o `<head>` e a ordem das seções (`<!-- @secao hero -->` etc.); o plugin `secoes` do `vite.config.js` troca cada marca pelo `src/sections/<nome>.html` no dev e no build. Os textos estão nesses HTML.
- **O CSS é uma folha só**, `src/styles/site.css` (por `@import`: as fontes, `tokens.css`, `mascote.css`, `base.css`, `cursor.css` e uma folha por seção), ligada por `<link>` no `<head>`. Antes dela, inline: o script que marca `js`, `reduzido` e `toque` no `<html>` (com a trava que tira o `js` em 4 s se o JS não subir), o fundo e a abertura. Nunca importe CSS pelo JS: no dev do Vite ele chega depois dos módulos e a página pinta crua por um instante.
- **Os nomes das seções no código são os do kit**; o conteúdo é o da Prado:

  | no código (`src/sections/`) | na página |
  |---|---|
  | `icones` | os ícones de traço, como `<symbol>` (`<use href="#i-...">`) |
  | `carregando` | a abertura: o nome "PRADO" com o sol atrás do O, que esmaece antes do clarão |
  | `topo` | a nav, a fita "Chama no zap" e o menu de tela cheia |
  | `hero` | o começo da página (ver acima) |
  | `numeros` | as frases (`#frases`): o lugar do cartão, o título "Energia que cuida do seu bolso." e o bento (Sol na tomada, 3 frentes, 1 foto, No campo, Toledo-PR) |
  | `susto` | capítulo 1, "O susto do mês": a conta de luz, o sol e as quatro frases, com o palco preso |
  | `consertos` | capítulo 2, "Como funciona na prática": os quatro passos para escolher, com antes e depois |
  | `entregues` | capítulo 3, "Obra da Prado, foto de verdade": as duas fichas (campo e limpeza do ar) e as duas fotos em polaroide |
  | `servicos` | capítulo 4, "Da tomada ao telhado": os serviços em pílulas e a faixa de palavras |
  | `orcamento` | "Seu orçamento começa aqui" (a chamada final): o serviço e a faixa da conta, sem preço na tela |
  | `rodape` | links, quatro cartões e o nome gigante |
  | `zapbar` | a barra fixa do WhatsApp e o fio de progresso no alto da tela |
- **Módulos** (`src/motion/`, cada um explica o que faz no cabeçalho): `main.js` liga tudo; `carregando.js` (a abertura que acompanha o download de verdade e o `adianta()`, que aquece as imagens do resto da página no tempo ocioso), `abertura.js` (a entrada do hero), `hud.js` (as quatro peças em volta da casa e o passo do passeio), `passagem.js` (a cena do hero fecha até virar o cartão dos números), `rosto.js` (a cara do mascote; o desenho da cara mora nele) com `telas.js` (os cantos da tela de cada pose, escrito pelo `fonte/imagens.mjs`), `entradas.js` (texto por marco), `adesivos.js`, `servicos.js` (o mascote espiando, as pílulas e o evento `patch:defeito`, que leva o serviço ao orçamento), `susto.js` (o capítulo 1: a rolagem anda a conta, o sol e o céu; as frases e os golpes por marco), `consertos.js` (a escolha do passo, a troca do cartão, o arrastar, o prêmio e os ladrilhos), `orcamento.js` (a mensagem do WhatsApp e a prévia que digita), `progresso.js` (o fio e os pontos dos capítulos), `rodape.js` (o nome que se junta e o sol que nasce atrás do O), `entregues.js` (as fichas que entram com o carimbo), `zapbar.js` (a barra fixa: entra depois do hero e some com o formulário do orçamento na tela), `topo.js`, `cursor.js` (o mascote chapado, só com mouse), `smooth.js` e `guia.js` (o Lenis, só na roda do mouse, e o freio dele), `scrollbar.js`, `rolando.js`.
- **As medidas do mascote** moram em dois arquivos escritos pelo `npm run imagens`, nunca à mão: `src/styles/mascote.css` (a proporção de cada pose e a caixa da tela da pose `oi`, que a fita do topo usa) e `src/motion/telas.js`.

## Design system
- **Cores em papéis** (`src/styles/tokens.css`), nunca pelo nome solto no CSS das seções. Os nomes são os do kit: `--preto` é o **grafite quase preto** `#101114` (fundo das seções escuras); os cartões no escuro vão de `--cartao` `#08090b` a `--cartao-fim` `#4a2210` (laranja queimado), com fio `--fio` `#3d3431`; texto `--texto` `#fff4ec` e apoio `--apoio` `#cdbfb6`. A marca é o **laranja** do logo da Prado: `--marca` `#ff6a1f`, com `--marca-funda` `#1748a8` (o azul do ar-condicionado, no cartão sobre o laranja), `--marca-fio`, `--marca-texto` (escuro), `--marca-apoio` e `--marca-escura` `#c03f00` (o laranja em texto sobre o branco ou o claro). `--mascote` `#f1f5f6` é o corpo do mascote nos desenhos chapados e `--sol` `#ffb21a` o sol. A cara: `--tela-luz` e `--tela-halo`. O escuro também está no estilo inline e no `theme-color` do `index.html`: mudou um, mude os outros.
- **Contraste sobre o laranja**: o texto é sempre escuro (`--marca-texto`, `--preto`), nunca branco (o branco sobre `#ff6a1f` não chega a 3 : 1). O destaque dos títulos nas seções laranja é uma tarja escura com a letra laranja. Sobre o branco, o laranja em texto é o `--marca-escura`. No cartão azul (`--marca-funda`) o texto é branco.
- **Tipo**: Anybody variável, peso 900 e largura 125% (800 e 150% no logo), em caixa alta nos títulos e nos números; Outfit variável no texto, na nav e nos botões.
- **Escala**: `--su` é 1 px de verdade até 1280 de largura e só encolhe abaixo. O texto corrido, a nav e os botões vão em px fixos (nada abaixo de 12 px).
- **Forma**: cartões com raio de 25 px, pílulas e botões de 100 px; o adesivo 3D do sol colado no cartão "No campo"; o sol atrás do O do logo.
- **Tom**: direto e simpático, frases curtas, sem tecniquês nem exclamação; o humor fica no mascote. Nada de promessa em número.

## Regras do mascote
- **A cara não está na imagem.** As poses têm o vidro apagado, e a cara (`rosto.js`) é uma camada SVG encaixada nos quatro cantos da tela de cada pose por uma matriz afim. Não troque por uma imagem do mascote com cara: some o olhar, a piscada e o sorriso.
- **Calmo de propósito**: os olhos seguem o cursor numa curva só, ele pisca uma vez a cada 3,6 a 7,2 s e a única expressão é a feliz. No toque, olha para a frente.
- **Quando ele sorri**: no hover do cartão "1 foto", com o cursor numa pílula de serviço e com o serviço e a conta marcados no orçamento. Sorriso por hover só com o mouse andando.
- **As cinco poses**: `frente` (o cartão "1 foto" e o último cartão do rodapé), `oi` (a borda direita dos serviços e a fita do topo), `heroi` (a borda esquerda dos serviços, com o raio na mão), `pulo` (sem uso nesta versão) e `cintura` (o orçamento).
- **O sol fica em cima do corpo**, então a tela começa uns 17% abaixo do topo da imagem: onde ele espia do pé de um cartão (`.bento__mascote`, `.rodape__mascote`), o `bottom` já conta com isso.

## Regras de movimento
- **Presos à rolagem só imagem e forma**: a cena do hero fechando até o cartão, a conta e o sol do capítulo 1, o mascote espiando nos serviços e as metades do nome no rodapé. "Como funciona" não prende a rolagem: quem troca o passo é a pessoa. **Texto entra por marco**, nunca revelado pela rolagem.
- **A passagem** (`passagem.js`): o palco do hero fica preso; depois de `--hero-texto` de rolagem, a cena (`.hero__cena`) fecha por `clip-path: inset()` em linha reta até o lugar do cartão (`.numeros__cartao`, invisível e medido) e o laranja aparece em volta. As três medidas (`--tela`, `--hero-texto`, `--passagem`) ficam no alto de `sections/hero.css`. Serve a qualquer peça: uma imagem de fundo transparente numa caixa, com a pose de repouso em `--repouso-*`.
- **Os ladrilhos** (`consertos.js`) viram quando o cartão escolhido assenta com o palco na tela, com duração fixa; parada, a foto é uma imagem só.
- **O susto** (`susto.js`): a seção tem 430svh e o palco é `sticky`. `MARCOS` diz onde cada frase entra; as faixas de rolagem de cada forma estão em `quadro()`. Nada de número na conta: as barras e o total são desenho.
- **A abertura** (`carregando.js`): o nome "PRADO" entra letra a letra com o sol atrás do O, um fio acompanha o download de verdade (só das imagens do hero e do topo, das fontes e da casa em WebGL; curva mínima de 1,6 s, teto de 8 s), as letras esmaecem, o sol vai para o centro e um disco creme toma a tela; aí entra o hero. O resto das imagens carrega depois, sob demanda. Não troque por vídeo, por contador nem por uma frase.
- **O passeio do hero** (`passagem.js` + `hud.js`): antes de a cena fechar, o palco fica preso por `--hero-texto` (170svh; 175svh no celular). O texto sobe, a casa vai para o centro e cresce até caber, e as quatro peças têm cada uma o seu marco (`MARCOS`), com a casa reagindo (o brilho varre os painéis, a luz muda de lado, as janelas esquentam). Acima de 1100 px as peças já entram na abertura e o marco só põe uma em destaque (`foco`); abaixo, elas nascem escondidas e aparecem uma a uma, duas acima e duas abaixo da casa (`revela`). Só depois de `SOLTA` começa o fechamento.
- **A rolagem**: Lenis só na roda do mouse (`lerp` 0,11), com freio (`FOLGA` 0,7); no toque, a nativa. As âncoras viajam com duração proporcional à distância. Hover só com mouse, travado enquanto a página rola sob o cursor parado.
- **60 quadros**: o que anda a cada quadro anda só por `transform` e `opacity` escritos direto no elemento. Nada de variável CSS trocada a cada quadro numa peça com muitos filhos, de `backdrop-filter`, de máscara ou `mix-blend-mode` em camada grande, de animação infinita em camada de tela cheia, nem de `offset-path`. O shader da casa faz quatro leituras de textura e baixa a resolução sozinho se os quadros atrasarem.
- `prefers-reduced-motion`: sem Lenis, abertura sem animação, a passagem pulando da tela cheia para o cartão, os ladrilhos trocando sem virar, os marcos instantâneos, a faixa parada, o capítulo 1 solto (as quatro frases em fila e a conta no estado final) e a troca de passo sem animação.

## Desempenho e celular
- Primeira pintura nunca crua: a página nasce na cor do fundo (inline no `<head>`), a folha vem por `<link>`.
- Imagens em WebP, com versão menor no `srcset` (mascote) e em 720 e 1080 (como funciona).
- Nada de `backdrop-filter`, `filter: blur` ou `drop-shadow` em peça que anda com a rolagem.
- Nunca rolar para o lado. Alturas em `svh`, nunca `100vh` sozinho nem `dvh`. Alvos de toque de 40 px ou mais. Sem cursor próprio no toque.
- Conferir em 1440 × 900, 1440 × 810, 1280 × 720 e 1920 × 1080; no celular em 390 × 844, 393 × 659, 375 × 553 e 360 × 640; e num tablet em pé (768 × 1024).

## As imagens: de onde vêm
As fotos de "Obras" são da Prado, recortadas dos posts do Instagram (de 360 a 640 px; o antes e depois da limpeza saiu de uma arte com texto e tem 486 × 135); o resto é ilustração, e o rodapé avisa. Quando mandarem as fotos originais, troque em `public/media/obra-*.webp`. Tudo o que está aí pode ser trocado:
- **O mascote e os adesivos** são modelos 3D feitos em código (`fonte/render/mascote.html`, Three.js) e renderizados no Chromium sem tela: `node fonte/render/mascote.mjs [pose…]` grava `fonte/originais/mascote-<pose>.png` e `-recorte.png` (e os adesivos do sol e do painel direto em `public/media/`). Depois, `npm run imagens`.
- **As oito imagens de "Como funciona"** são quatro cenas diferentes (a conta de luz e o celular, a conta e a folha do orçamento, o telhado ganhando os painéis, a conta com as moedas dos créditos) e saem de `fonte/render/casa.html`; por cima do lado "depois" há uma camada viva em CSS (`.caso__vivo`: o visto do balão, o selo do orçamento, o brilho nos painéis, as moedas caindo), ligada só com a foto parada e à vista: `node fonte/render/casa.mjs` grava `fonte/originais/conserto-{conta,orcamento,instalacao,creditos}-{antes,depois}.png`. Depois, `npm run imagens`.
- **`npm run imagens`** (`fonte/imagens.mjs`) transforma o que estiver em `fonte/originais/` nos WebP de `public/media/`, mede a tela do mascote e acerta `telas.js`, `mascote.css` e os `<img>` das seções. Os tipos de "Como funciona" estão em `CONSERTOS`, no começo do arquivo.
- Os renders precisam do `three` (dependência de desenvolvimento) e de um Playwright com Chromium (`PLAYWRIGHT=/caminho`, se não achar sozinho). Detalhes em `fonte/LEIA.md`.
- Mais fotos de obras entram em "Obras" (`sections/entregues.html`): um `li.foto` na fila de polaroides. Com quatro ou mais, a fila pode andar sozinha: tire a classe `galeria--parada` e repita as fotos no fim, com `aria-hidden`, para a faixa dar a volta sem pulo.

## O que muda e onde
Os caminhos são de `src/` salvo quando escrito.

| o quê | onde |
|---|---|
| WhatsApp | o `data-zap` e o `href` do "Mandar no zap" (`sections/orcamento.html`), o botão e a peça do zap do hero (`sections/hero.html`), a barra fixa (`sections/zapbar.html`), o menu (`sections/topo.html`), o passo 1 de `sections/consertos.html` e os links do rodapé (`sections/rodape.html`): só dígitos, `55` + DDD + número (hoje `5545999678492`; o segundo número, (45) 99116-6473, só aparece no cartão "No zap" do rodapé, como `tel:`) |
| Instagram | `sections/numeros.html` e `sections/rodape.html` |
| A mensagem do WhatsApp | `motion/orcamento.js` (`SERVICOS` e `CONTAS`); a mensagem pronta dos links diretos está no `?text=` de cada `href` |
| Serviços | as pílulas de `sections/servicos.html` (`data-defeito`: `solar`, `campo`, `ar`, `limpeza`, `materiais`) e as opções de `sections/orcamento.html`, com os nomes e as mensagens em `motion/orcamento.js` |
| As frases do bento e do rodapé | `sections/numeros.html` e `sections/rodape.html` (só o que a Prado publicou) |
| Como funciona | os quatro cartões de `sections/consertos.html` e as imagens (acima) |
| Obras | as fichas e as polaroides de `sections/entregues.html`, com as fotos em `public/media/obra-*.webp` |
| A cidade | Toledo-PR: o selo e o subtítulo do hero, o cartão do bento, o menu, o rodapé e o `<title>` |
| Logo | "PRAD" + o O com o sol + "ENERGY" (`sections/topo.html`), as metades "PRA" + "DO" do rodapé (`sections/rodape.html`) e a abertura (`sections/carregando.html`); o ícone da aba é `public/marca.svg` |
| Cores | `styles/tokens.css` (e o escuro no `index.html`) |

## Como checar
- `npm run build` sem erro e sem aviso; `npx vite preview` com o console limpo.
- A abertura, o hero, o passeio e a passagem até o cartão; o mascote olhando o cursor no cartão "1 foto", nos serviços, no orçamento e no rodapé; a fita "Chama no zap" mostrando o mascote no hover.
- O capítulo 1 do começo ao fim (as frases trocando, o carimbo, as moedas, o sol, o selo), as pílulas de serviço (levam ao orçamento com o serviço marcado), as abas, as setas, o teclado, o arrastar, o antes e depois e a faixa do prêmio de "Como funciona", as fichas de "Obras", a prévia digitando no orçamento, o fio de progresso, o orçamento (a mensagem do "Mandar no zap" para `wa.me/5545999678492`), a barra fixa do WhatsApp (entra depois do hero, some no formulário), o menu (Esc fecha) e "Voltar ao topo"; o nome do rodapé se junta e o sol nasce atrás do O.
- Celular nos tamanhos acima, sem rolar para o lado, e o `dist/` numa subpasta com um servidor estático de verdade: sem 404.

## Regras ao mexer
- Nada de dado inventado como se fosse da Prado (ver a lista lá em cima). Depoimento só de cliente real, com autorização.
- Mantenha o que dá o efeito: a cara em código sobre a tela apagada, a cena que fecha até o cartão presa à rolagem, texto por marco e imagem presa à rolagem, os ladrilhos só durante a virada, o freio da rolagem, a primeira pintura sem página crua, CSS só por `<link>`, imagens pedidas pelo HTML em `/media/...`.
- Ainda falta a Prado mandar ou confirmar: o logo em alta resolução (ou em vetor), as fotos originais das obras, o endereço (os posts escrevem a rua de dois jeitos), se o segundo número também é WhatsApp, horário de atendimento, e-mail, a região que atende, as marcas que trabalha, se quer preços ou condições (do Plano Safra, por exemplo) no site e qualquer outro número que queira publicar.
