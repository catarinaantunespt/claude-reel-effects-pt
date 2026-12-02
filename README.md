# Effects: edita os teus vídeos com o Claude (guia para quem nunca fez isto)

## Para que serve?

Se gravas vídeos a falar para a câmara (Reels, TikToks, Shorts), esta skill deixa o **Claude editar o vídeo por ti**. Em vez de abrires um programa de edição, escreves o que queres em português normal e o Claude faz o trabalho:

- **Legendas** palavra a palavra, com as palavras importantes destacadas.
- **Efeitos visuais** que seguem a tua cara, como palavras gigantes atrás da cabeça, logótipos de marcas, cartões flutuantes, checklists e notificações de iMessage.
- **Cortar as pausas** e os silêncios, para o vídeo ficar com ritmo.
- **Sons discretos** que entram quando cada efeito aparece.

No fim recebes um vídeo novo (`.mp4`). O original não é alterado.

> Uma "skill" é um conjunto de instruções e ferramentas que ensina o Claude a fazer uma tarefa específica. Esta ensina-o a editar vídeo.

---

## O que precisas

1. **Claude Code** (a app de computador do Claude, no separador "Code").
2. **Esta skill** instalada (passo 1 abaixo).
3. **Um vídeo** teu a falar para a câmara. Um vídeo vertical, gravado no telemóvel, funciona melhor.

Não precisas de saber programar. O Claude instala sozinho o que faltar (ffmpeg e Python) na primeira vez, e isso demora 1 a 3 minutos.

---

## Passo a passo

### 1. Instalar a skill (uma só vez)

Descarrega este repositório (botão verde **Code → Download ZIP**), abre o ZIP e copia a pasta lá de dentro para:

```
C:\Users\O_TEU_UTILIZADOR\.claude\skills\effects
```

Dentro dessa pasta tem de ficar o ficheiro `SKILL.md`.

Se não encontrares a pasta `.claude`, é uma pasta escondida. Cola o caminho acima na barra de endereço do Explorador de Ficheiros. Também podes pedir ao Claude: *"instala esta skill por mim"*.

### 2. Abrir o Claude Code

Abre a app do Claude e vai ao separador **Code**. Escolhe a pasta onde tens o teu vídeo.

### 3. Arrastar o vídeo para a conversa

Arrasta o ficheiro de vídeo para a caixa de mensagem.

### 4. Dizer o que queres

Escreve o pedido como falarias com uma pessoa. Alguns exemplos:

| Queres... | Escreve... |
|---|---|
| Só legendas | `/effects adiciona legendas` |
| Um efeito num momento | `/effects orbit dos 3 aos 6 segundos` |
| Cortar as pausas | `/effects corta as pausas` |
| Uma edição completa | `/effects faz-me a edição completa deste reel` |
| Ver as opções | `/effects mostra-me a lista de efeitos` |

Na primeira vez, o Claude pergunta o teu nome e o teu @ do Instagram. Alguns efeitos mostram um cartão de perfil com esses dados.

### 5. Esperar e ver o resultado

O Claude faz, por esta ordem:

1. Prepara o programa (só na primeira vez).
2. Ouve o vídeo e escreve as palavras com a hora a que cada uma é dita.
3. Cria um plano de efeitos e verifica umas imagens de teste, para ver se nada tapa a tua cara ou fica cortado.
4. Gera o vídeo final e diz-te onde está, normalmente ao lado do original, com o nome `..._effects.mp4`.

**Vê sempre o vídeo antes de publicar.** O Claude faz um rascunho e a decisão final é tua.

---

## Dicas para um bom resultado

- Cada efeito dura **1,5 a 4 segundos**. Um efeito a cada 3 a 6 segundos é suficiente.
- Se o Claude se enganar numa palavra (por exemplo, um nome de marca), diz-lhe qual era a certa.
- Se pedires efeitos em segundos exatos, **não cortes as pausas**, porque os tempos mudam depois dos cortes.
- Podes pedir mais sons ou menos sons ("sem sons", "sons mais baixos").
- Para vídeo em 4K, pede-o expressamente. Demora mais.

---

## Tabela de efeitos

Escreve o nome da coluna "Escreve" no teu pedido (por exemplo, `/effects orbit`).

| # | Escreve | O que acontece |
|---|---|---|
| 1 | `noise` | Reels vão-se empilhando atrás da tua cabeça |
| 2 | `lineup` | Cartões numerados abrem em leque por cima da tua cabeça |
| 3 | `locked-on` | Cantos de mira fixam-se na tua cara e a câmara segue-te |
| 4 | `orbit` | Os teus reels giram à volta da tua cabeça, ficando atrás de ti na parte de cima |
| 5 | `lean-in` | Um zoom rápido numa palavra |
| 6 | `backdrop-word` | Uma palavra gigante cai atrás de ti |
| 7 | `spotlight` | Apaga as luzes e deixa só a ti iluminado(a) |
| 8 | `the-bill` | As tuas instruções são impressas como um talão |
| 9 | `moody` | Um tratamento de cor dramático |
| 10 | `swipe` | Um deslizador de antes e depois |
| 11 | `todo` | Uma checklist ao lado da cabeça que vai sendo riscada enquanto falas |
| 12 | `comment-box` | Um comentário de Instagram escreve-se sozinho e é publicado |
| 13 | `tap` | Um botão "Seguir" muda para "A seguir" |
| 14 | `pause-point` | Imagem congelada com uma seta desenhada à mão |
| 15 | `uninstall` | Uma barra de desinstalação com glitch parte o ecrã |
| 16 | `reel-frame` | O teu vídeo encolhe e vira um cartão de reel |
| 17 | `shortcut-rain` | Teclas de teclado chovem atrás de ti |
| 18 | `reject-stamp` | Um carimbo vermelho enorme bate no ecrã |
| 19 | `countdown-flip` | Um relógio de 3, 2, 1 por cima da cabeça |
| 20 | `rabbit-hole` | A sala vira um túnel atrás de ti |
| 21 | `cover-star` | Ficas na capa de uma revista |
| 22 | `scribble` | Rabiscos de marcador desenham-se à tua volta |
| 23 | `glass-widgets` | Widgets de vidro fosco e mini-artefactos flutuam à volta da cabeça |
| 24 | `red-collage` | Tu a preto e branco, uma palavra vermelha gigante atrás e três linhas a entrar com força |
| 25 | `split-headline` | Um cartão com título desliza de cima e empurra-te para a metade de baixo |
| 26 | `pastel-word` | Sala lavanda, uma palavra gigante atrás de ti e um cartão de perfil a ser seguido |
| 27 | `check-pills` | Sala de papel quadriculado, os teus reels afixados atrás e pílulas azuis a serem clicadas |
| 28 | `timeline` | Visual de filme vermelho escuro, com uma linha de edição e um cursor a brilhar |
| 29 | `headline-box` | Um zoom com um título limpo de duas linhas |
| 30 | `profile-wall` | A grelha dos teus reels enche a parede enquanto um contador sobe |
| 31 | `tier-list` | Cai uma tier list e o Claude voa para o nível S |
| 32 | `broll-split` | B-roll em cima com um autocolante de preço e tu em baixo |
| 33 | `phone-fan` | Os teus reels abrem em leque como uma mão de telemóveis |
| 34 | `dot-reveal` | A tua imagem forma-se com pontos brilhantes e depois fica nítida |
| 35 | `headline-wall` | Os teus títulos empilham-se atrás da cabeça e depois surge um total à frente |
| 36 | `checklist` | Uma lista de tarefas do Claude debaixo do queixo, cada passo fica verde |
| 37 | `liquid-glass-graph` | Um cartão de vidro líquido com um gráfico que sobe e um número que conta |
| 38 | `carousel-spin` | Os teus reels giram à tua volta num carrossel 3D |
| 39 | `match-cut` | Páginas de notícias cortam numa palavra, fixas atrás da tua cabeça |
| 40 | `apple-toggles` | Interruptores de iPhone ligam-se debaixo do queixo, uma linha de cada vez |
| 41 | `led-sign` | As luzes descem e um letreiro LED escreve-se atrás de ti |
| 42 | `slow-push` | Um zoom lento e cinematográfico enquanto o fundo desfoca |
| 43 | `over-the-shoulder-zoom` | Zoom para um canto, aparece um gráfico de vidro líquido ao lado da cabeça, depois o outro canto com um segundo gráfico |
| 44 | `messages` | Notificações de iMessage aparecem uma a seguir à outra com um brilho suave |
| 45 | `place-in-grid` | Encolhes para o centro da tua grelha 3x3 de perfil e os teus reels surgem à volta com as visualizações |
| 46 | `tape-label` | Uma fita amarela com a tua frase cola-se ao teu peito |
| 47 | `select-resize` | Uma caixa de seleção azul agarra o teu número e um cursor arrasta-o para maior |
| 48 | `wave-trim` | As partes silenciosas da voz são cortadas no ecrã até sobrarem só as palavras (para cortar pausas a sério, pede ao Claude "corta as pausas") |
| 49 | `huge-strike` | Uma palavra serifada gigante enche a parede atrás de ti e depois é riscada a vermelho |
| 50 | `crayon-write` | Um lápis de cera vermelho escreve a palavra atrás da cabeça e sublinha-a |
| 51 | `fan-build` | As capas dos teus reels são distribuídas em leque atrás da cabeça, uma de cada vez |
| 52 | `pop-word` | Uma palavra enorme e a negrito salta atrás da cabeça, em cor da marca, amarelo ou branco |
| 53 | `logo-link` | Dois logótipos reais de marcas surgem ao lado da cara, unidos por uma linha tracejada que passa atrás da cabeça |
| 54 | `card-drop` | Deslizas para baixo e um cartão flutuante com o teu screenshot aparece por cima |
| 55 | `halftone-paper` | Uma página de papel creme com o teu recorte em baixo à direita e as tuas palavras a formarem-se em cima, com palavras-chave vermelhas em serifa |
| + | `captions` | Legendas palavra a palavra em estilo `clean`, `bold`, `pill` ou `grey` |

---

## E noutras ferramentas? (ChatGPT e outras)

Esta skill foi feita para o **Claude Code**, e é aí que está pronta a usar. Mas a parte pesada são apenas ficheiros e programas no teu computador (Python e ffmpeg), por isso depende de a ferramenta conseguir correr programas.

| Ferramenta | Funciona? |
|---|---|
| **Claude Code** | Sim. É o caminho recomendado. |
| **ChatGPT normal (site ou app)** | Não. Não consegue correr programas nem editar os ficheiros do teu computador. |
| **Ferramentas de código da OpenAI (por exemplo, Codex)** | Provavelmente, com adaptação. Precisas de copiar a pasta para o sítio onde essa ferramenta lê instruções e de lhe pedir para seguir o `SKILL.md`. **Não foi testado.** |

Se quiseres experimentar noutra ferramenta, o ficheiro a dar-lhe é o `SKILL.md`. É lá que estão todas as instruções, os passos e as opções de cada efeito. Os caminhos e comandos estão escritos para o Claude Code, e pode ser preciso ajustá-los.

---

## Perguntas frequentes

**Preciso de pagar alguma coisa para estes efeitos?**
A skill é gratuita (licença MIT). Precisas de acesso ao Claude Code.

**O meu vídeo sai do computador?**
Não. A transcrição e a edição correm no teu computador. Só na primeira vez é descarregado da internet o modelo que "ouve" as palavras (cerca de 1 minuto).

**Deu erro na primeira vez.**
Diz ao Claude o que apareceu. Normalmente falta o `ffmpeg` ou o Python, e ele instala.

**Posso usar com vídeos horizontais?**
Pode funcionar, mas a skill foi pensada para vídeo vertical de telemóvel.

