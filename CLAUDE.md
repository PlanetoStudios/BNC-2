# Brand New Criminal 2

Sequência de Brand New Criminal. Jogo 2D de ação em mundo aberto, inspirado em GTA, todo em português do Brasil. O jogador controla **Weslley Ribeiro**, que saiu do Povoado Boa Vista para começar uma vida nova na **Favela Tabajara**, uma favela baiana fictícia. Funciona no navegador do celular e do computador e pode ser instalado como app (PWA).

## Arquivos

- `index.html`: o jogo inteiro (HTML, CSS e JavaScript em um único arquivo, sem build e sem dependências além das fontes Bungee e Rubik do Google Fonts).
- `manifest.json`: manifesto do PWA.
- `sw.js`: service worker. **Ao mudar o jogo, troque a constante `VERSAO` (`bnc2-v1` → `bnc2-v2`...)** para os aparelhos baixarem a atualização.
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`: ícones do app.
- `historia.md`: história, personagens e missões.

## Como o código está organizado (dentro do `<script>` do HTML)

- **Mapa:** grade de tiles (`T=32` px). `NB=24` quarteirões por lado, `N=NB*10+2=242` tiles (7744 px, cerca de 3 vezes a área do 1). Cada quarteirão tem 10 tiles e as ruas ficam nos tiles onde `i%10<2`. Tipos de tile: 0 rua, 1 calçada/beco, 2 sólido, 3 grama, 4 água (sólida), 5 areia, 6 concreto.
- `SPEC` fixa quarteirões especiais; `bType()` decide o resto por região: favela (`bx<=9`, `by<=17`), Centro Histórico (`pelo`), Cidade Baixa (`predio`), Barra Nova (`condo`), Mangue Seco, Porto da Ribeira e a orla (`x>=SAND=212`, mar em `x>=SEA=220`).
- Na favela, cada quarteirão tem **becos** (tiles 1 no meio do quarteirão) por onde dá para passar a pé e de moto. `favZ(x,y)` diz se um tile está na zona da favela.
- **Desenho do mapa em pedaços:** o mapa é grande demais para um canvas só, então `chunk(cx,cy)` desenha pedaços de 1024 px sob demanda e guarda os mais usados (`chunks`, limite `chMax`). `drawWorld(g,X0,Y0,X1,Y1)` desenha uma região; `drawBlock` desenha cada quarteirão. Tudo usa sementes fixas por tile e por quarteirão (`hsh`), para o mesmo lugar sair igual em pedaços diferentes. `buildMini()` desenha o minimapa.
- **Dia e noite:** `dayT` (0 a 1) avança um dia a cada 8 minutos. `darkness()` escurece a tela à noite e acende postes, faróis dos carros e o farol (`GLOW`, `BEAM`). O relógio aparece no HUD (`#clk`).
- `P` guarda portas e pontos; `ENTER` lista onde dá para entrar; `ROOMS` define os interiores.
- **Veículos:** `MODELS` (trânsito, com várias motos). O campo `sty` muda o desenho em `drawCar` (`moto`, `trator`, `suv`, `buggy`, `escada`, `kombi`, `taxi`). Motos têm física própria em `drive` (aceleram e freiam mais rápido, viram até paradas) e colisão menor (`HITM`), então passam nos becos. Motos e carros estacionados aparecem pelas calçadas.
- **Concessionária Roda Bahia** (quarteirão 13,9): `VEH` lista os veículos à venda; `veh` guarda os comprados e `vsel` o que está em uso. `spawnOwn` cria o veículo escolhido na garagem da laje; `useVeh` coloca na porta da concessionária.
- **Lojas:** `openShop(modo)` com `boca` (ferro-velho: escopeta, submetralhadora, colete), `armas` (Loja de Armas do Sargento, quarteirão 16,6: tudo, inclusive fuzil e bazuca) e `conce`.
- **Cenas de cinema:** `CUTS.intro` (Weslley sai do povoado e chega na Tabajara) e `CUTS.final` (Weslley é preso depois da última missão). Cada cena é uma lista de tomadas (`shots`) com `d` (duração), `draw(g,t)`, legendas `subs` e `cap` (local). São desenhadas em código num canvas de 1280×720 (`cutFrame`) e tocam como vídeo com `playCut(nome, aoTerminar)`; o botão Pular, Esc, Espaço ou Enter encerram. Dá para rever as duas no menu de pausa.
- **Gráficos extras:** tom dourado no fim de tarde e rosado no amanhecer (`soft-light`), brilho do sol no mar, janelas acesas à noite, lanternas de freio, poeira na areia e nas ruas da favela, pedestres de boné.
- **Missões:** array `MISS`. Tipos de etapa: `go`, `car`, `lose`, `kill`, `steal`, `race` (com `route`), `buy`, `collect` (passar por `n` pontos sorteados perto de `at`; `fav:1` limita à favela) e `tail` (seguir um carro por `dur` segundos sem passar de `max` de distância). `heat` numa etapa liga as estrelas. `end:1` mostra a tela final.
- **Saves:** `localStorage`, automático em `bnc2-save`, espaços em `bnc2-slot-1..3` (não mistura com os saves do 1).

## Convenções

- Todo texto do jogo em português do Brasil, com humor leve.
- Precisa funcionar no celular: joystick à esquerda, botões Carro/Falar e Atirar à direita; teclado WASD/setas, Espaço, E, Q, M, P.
- Manter tudo em um único arquivo HTML, sem frameworks.
- Para testar: servir a pasta com `python3 -m http.server` e abrir `http://localhost:8000/index.html`. Conferir no tamanho de celular (390×844) e de computador.

## Personagens

Weslley Ribeiro (protagonista, branco, de óculos, camisa verde), Tia Cida (dona da barraca de acarajé e da laje), Dona Zefa (senhora da igreja), Dendê (moto-táxi e rachas), Galego (oficina/desmanche), Painho (chefe do jogo do bicho), Boca (ferro-velho e armas), Delegado Barreto, Sargento Pimenta (loja de armas), Seu Valdir (concessionária), Doutor Mendonça (vilão, dono da Construtora), Repórter Lívia (TV Baía), Biel, Tonhão, Toinho e Escrivã Marta. Gangue rival: Bonde do Siri, da Ribeira.

## Sequência

João Lucas **não aparece** no 2. O Brand New Criminal 3 se passa em São Paulo, com **João Lucas e Erik**. O 2 termina com o anúncio do 3.
