# Edição: cortes, zoom, legenda, efeitos e volume

Depois que o vídeo fica pronto, edite: corte erros, falas repetidas e pausas, ponha legenda e
alguns efeitos sonoros e ajuste o volume para o padrão do Reels e do TikTok. Vale também para um
vídeo que a própria pessoa gravou e pediu para editar.

Tudo roda no computador da pessoa, com ferramentas gratuitas, e leva cerca de um minuto por vídeo.

## Precisa de terminal

A edição precisa de uma conversa com terminal: Claude Code ou Codex, no app ou no terminal. No
Claude ou no ChatGPT pelo navegador, entregue o vídeo sem edição e diga em uma linha que a edição
automática precisa do Claude Code ou do Codex.

## Ferramentas (só na primeira vez)

Tudo fica na pasta `~/.video-ugc/ferramentas` (no Windows, `%USERPROFILE%\.video-ugc\ferramentas`).

| Ferramenta | Para quê | Tamanho |
|---|---|---|
| FFmpeg e FFprobe | cortes, zoom, legenda, efeitos, volume | 80 a 150 MB |
| auto-editor | transcrever a fala com o tempo de cada palavra | 30 a 45 MB |
| Modelo de fala do Whisper | transcrever, fora do Mac novo | 466 MB, baixado uma vez |

**Antes de instalar**, confira o que já existe. Se `ffmpeg -hide_banner -filters` listar
`subtitles`, use esse FFmpeg. Se `auto-editor whisper --help` funcionar, use esse auto-editor.

**Antes de pedir a permissão**, diga à pessoa em uma linha: "Vou instalar ferramentas gratuitas de
edição (FFmpeg e auto-editor), numa pasta só sua. Você só aprova os comandos." Nunca peça senha.

### Mac

```
P=~/.video-ugc/ferramentas; mkdir -p "$P" && cd "$P"
A=$(uname -m | sed 's/x86_64/amd64/')
curl -fL -o ffmpeg.zip "https://ffmpeg.martin-riedl.de/redirect/latest/macos/$A/release/ffmpeg.zip"
curl -fL -o ffprobe.zip "https://ffmpeg.martin-riedl.de/redirect/latest/macos/$A/release/ffprobe.zip"
unzip -o ffmpeg.zip && unzip -o ffprobe.zip && rm ffmpeg.zip ffprobe.zip
curl -fL -o auto-editor "https://github.com/WyattBlue/auto-editor/releases/latest/download/auto-editor-macos-arm64"
chmod +x ffmpeg ffprobe auto-editor
./ffmpeg -version | head -1 && ./auto-editor --version
```

- Mac com chip Intel (`uname -m` responde `x86_64`): as versões novas do auto-editor não trazem
  mais o arquivo para Intel. Se o Mac tem Homebrew, use `brew install auto-editor`. Se não, na
  página https://github.com/WyattBlue/auto-editor/releases pegue a versão mais recente que ainda
  tem `auto-editor-macos-x86_64`.
- Baixado pelo `curl`, o Mac não mostra o aviso de "desenvolvedor não identificado". Se aparecer,
  a pessoa clica em Abrir em Ajustes do Sistema > Privacidade e Segurança.

### Windows (PowerShell)

```
$P="$env:USERPROFILE\.video-ugc\ferramentas"; New-Item -ItemType Directory -Force $P | Out-Null
winget install --id Gyan.FFmpeg -e --accept-source-agreements --accept-package-agreements
Invoke-WebRequest https://github.com/WyattBlue/auto-editor/releases/latest/download/auto-editor-windows-x86_64.exe -OutFile "$P\auto-editor.exe"
```

- O comando do `winget` aceita os termos do winget e do pacote do FFmpeg: diga isso à pessoa ao
  pedir a permissão.
- Se `ffmpeg` não for encontrado logo depois, use
  `$env:LOCALAPPDATA\Microsoft\WinGet\Links\ffmpeg.exe` ou abra um terminal novo.
- Windows em processador ARM: troque o arquivo por `auto-editor-windows-aarch64.exe`.
- Sem `winget` (Windows antigo) ou com o antivírus bloqueando: diga o que travou e entregue o vídeo
  sem edição.

### Linux

`sudo apt install ffmpeg` (pede a senha, que a própria pessoa digita no terminal dela) e o arquivo
`auto-editor-linux-x86_64` da mesma página de versões, com `chmod +x`.

### Modelo de fala

- **Mac com macOS 26 ou mais novo** (`sw_vers -productVersion`): use o modelo `apple`, que já vem no
  sistema. Na primeira vez, o Mac baixa sozinho o pacote do português. É o mais preciso nos tempos.
- **Os outros:** baixe o modelo uma vez.
  - Mac e Linux: `mkdir -p ~/.video-ugc/modelos && curl -fL -o ~/.video-ugc/modelos/ggml-small.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small.bin`
  - Windows: `New-Item -ItemType Directory -Force "$env:USERPROFILE\.video-ugc\modelos" | Out-Null; Invoke-WebRequest https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small.bin -OutFile "$env:USERPROFILE\.video-ugc\modelos\ggml-small.bin"`

O Whisper às vezes erra o tempo das palavras logo depois de uma pausa longa. Por isso a conferência
do passo 5 é obrigatória.

## Passo a passo de cada vídeo

Os comandos abaixo estão no formato do Mac. No Windows, os comandos do `ffmpeg` são os mesmos, numa
linha só; troque `~/` por `$env:USERPROFILE\`. Mensagens "Fontconfig error" podem ser ignoradas.

### 1. Prepare a pasta

- Crie `video-ugc/AAAA-MM-DD-nome-curto/` dentro da pasta em que a conversa trabalha.
- Baixe o vídeo gerado como `bruto.mp4` (`curl -fL -o bruto.mp4 "LINK"`) e salve o roteiro em
  `roteiro.txt`.
- Copie para dentro dela as pastas `edicao/fontes` e `edicao/sons` desta skill. Com tudo na mesma
  pasta, os caminhos da legenda funcionam igual no Mac e no Windows.
- Leia largura, altura, quadros por segundo e duração:
  `ffprobe -v error -show_entries stream=width,height,r_frame_rate,avg_frame_rate,color_transfer:format=duration -of compact bruto.mp4`

Vídeo gravado pela pessoa:
- Se `r_frame_rate` e `avg_frame_rate` forem diferentes, a taxa de quadros varia. Converta antes:
  `ffmpeg -i original.mov -vf fps=30 -c:v libx264 -crf 16 -pix_fmt yuv420p -c:a aac -b:a 192k bruto.mp4`.
- Se `color_transfer` for `arib-std-b67` ou `smpte2084`, o vídeo é HDR. Acrescente ao `-vf`, antes
  do `fps=30`: `zscale=t=linear:npl=100,format=gbrpf32le,zscale=p=bt709,tonemap=hable:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p,`.
  Compare um quadro antes e depois. Se as cores mudarem muito, avise a pessoa.

### 2. Transcreva com o tempo de cada palavra

```
~/.video-ugc/ferramentas/auto-editor whisper bruto.mp4 apple -l pt_BR -sw -o palavras.srt
```

Sem o modelo `apple`: troque `apple -l pt_BR` por `~/.video-ugc/modelos/ggml-small.bin -l pt`.

Cada bloco do `palavras.srt` é uma palavra com o início e o fim. O modelo `apple` emenda o fim de
uma palavra no começo da próxima; assim, uma pausa aparece como uma palavra longa demais (mais de
0,8 s) ou um intervalo entre palavras.

### 3. Compare com o roteiro e decida os cortes

Escreva `cortes.txt`, um corte por linha, com o motivo. Regras, em ordem:

1. **Fala repetida.** Quando uma frase sai duas vezes, fica a versão que bate com o roteiro. Se as
   duas baterem, fica a última completa. Corte do fim da última palavra boa antes dela até o começo
   da versão que fica.
2. **Fala errada.** Palavra que não está no roteiro, gaguejada ou palavra cortada no meio: corte,
   se houver uma versão boa da frase. Se o erro está no meio de uma frase sem outra versão, deixe:
   um pulo no meio da frase fica pior que um errinho. Avise a pessoa.
3. **Pausa longa.** Entre frases, pausa de 0,7 s ou mais vira 0,25 s. Se durante a pausa acontece
   uma ação que importa (abrir, mostrar, ler, revelar), olhe os quadros (passo 9) e deixe até 1,5 s
   do fim da ação, logo antes da próxima fala.
4. **Final.** Na criadora, deixe até 1,2 s depois da última palavra boa (o gesto final) e corte o
   resto. No momento real, não corte o gesto final: ele é o fim do vídeo.
5. **Começo.** Se há mais de 0,5 s antes da primeira palavra, deixe só 0,2 s.

Margens: o trecho que fica começa 0,12 s antes da primeira palavra e termina 0,2 s depois da
última. Arredonde cada tempo para um quadro: multiplique pelos quadros por segundo, arredonde e
divida de novo (a 24 quadros, em passos de 0,0417 s).

### 4. Corte

Cada corte vira um `between(t,INÍCIO,FIM)`, somados com `+`, e o final vira `gte(t,INÍCIO)`. A mesma
expressão vai no vídeo e no áudio. Exemplo com dois cortes e o final:

```
ffmpeg -y -i bruto.mp4 -vf "select='not(between(t,17.25,19.2917)+between(t,24.5833,27.1667)+gte(t,29.4167))',setpts=N/FRAME_RATE/TB" -af "aselect='not(between(t,17.25,19.2917)+between(t,24.5833,27.1667)+gte(t,29.4167))',asetpts=N/SR/TB" -c:v libx264 -crf 16 -preset medium -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart cortado.mp4
```

Sem cortes, copie `bruto.mp4` como `cortado.mp4`.

### 5. Confira as palavras

Transcreva `cortado.mp4` (mesmo comando do passo 2, com `-o cortado.srt`) e compare com o que devia
ficar.
- Palavra que sumiu perto de um corte: afaste esse corte 0,1 s da palavra e refaça o passo 4.
- Palavras grudadas bem no ponto do corte ("lembra.iguei"), mas com o tempo da palavra fora do
  trecho cortado no `palavras.srt`: foi a transcrição que juntou. Não refaça.

Os tempos do `cortado.srt` são os da legenda e dos efeitos.

### 6. Legenda

Copie `edicao/legenda-modelo.ass` como `legenda.ass` e troque as linhas `Dialogue` pelas do vídeo.
O molde funciona em qualquer vídeo vertical, de 720x1280 a 1080x1920.
- O texto é o que foi falado, com a grafia certa do roteiro: nome do produto, nomes, preço.
- De 2 a 4 palavras por linha, quebrando na pontuação e nas pausas. Nunca separe artigo do nome.
- Cada linha começa no início da primeira palavra e vai até o começo da próxima linha. Antes de uma
  pausa, termina 0,3 s depois da última palavra. Sem legenda onde não há fala.
- Números com algarismos na legenda: "R$ 39", "3 meses".
- Destaque em amarelo no máximo uma palavra por frase, a que carrega a ideia (o resultado, a dor,
  o produto): `{\c&H00E0FF&}palavra{\c&HFFFFFF&}`.
- Toda linha começa com `{\fscx85\fscy85\t(0,90,\fscx100\fscy100)}`, que faz a palavra "pular" na
  tela.

### 7. Zoom nos cortes

O zoom disfarça o pulo da imagem no corte. Na pasta editada, o vídeo alterna entre 100% e 108% a
cada corte: o primeiro trecho fica normal, o segundo com zoom, o terceiro normal, e assim por diante.
- O tempo de cada corte no vídeo cortado é o início do corte menos a soma dos cortes anteriores.
- Tamanho do zoom: largura e altura vezes 1,08, arredondadas para número par. 720x1280 vira
  778x1382; 1080x1920 vira 1166x2074.
- Vídeo sem cortes: um zoom só, de 2 a 4 s, na frase principal (o resultado ou a revelação).

### 8. Efeitos sonoros

| Arquivo | Quando | Volume |
|---|---|---|
| `whoosh.ogg` | em cada corte com zoom, começando 0,05 s antes | 0.35 |
| `pop.ogg` | na primeira legenda e numa palavra destacada importante | 0.45 |
| `ding.ogg` | uma vez, no resultado ou na revelação | 0.3 |
| `click.ogg` | quando ela aperta, abre ou fecha algo | 0.4 |

- No máximo um efeito a cada 3 s, e nunca em cima da palavra principal.
- No momento real, no máximo um efeito: ali o som do lugar é o que convence.
- Sem música. Se a pessoa quiser, ela põe a música no próprio Instagram ou TikTok na hora de postar,
  onde as músicas já são liberadas.

### 9. Junte tudo

Um comando faz o zoom, a legenda, os efeitos e o volume. Exemplo para 720x1280, com zoom entre
17,25 s e 22,53 s, um pop e dois whooshes:

```
ffmpeg -y -i cortado.mp4 -i sons/pop.ogg -i sons/whoosh.ogg -i sons/whoosh.ogg -filter_complex "[0:v]split[base][z0];[z0]scale=778:1382,crop=720:1280[zoom];[base][zoom]overlay=enable='between(t,17.25,22.53)'[vz];[vz]subtitles=legenda.ass:fontsdir=fontes[v];[1:a]adelay=700:all=1,volume=0.45[s1];[2:a]adelay=17200:all=1,volume=0.35[s2];[3:a]adelay=22480:all=1,volume=0.35[s3];[0:a][s1][s2][s3]amix=inputs=4:normalize=0:duration=first,loudnorm=I=-14:TP=-2:LRA=11[a]" -map "[v]" -map "[a]" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a aac -b:a 192k -ar 48000 -movflags +faststart final.mp4
```

- `adelay` é o momento do efeito em milissegundos. Cada efeito é uma entrada `-i` própria, mesmo
  repetindo o arquivo. `amix=inputs=` é o número de efeitos mais 1.
- Mais de um trecho com zoom: `between(t,A,B)+between(t,C,D)`.
- Sem zoom: `[0:v]subtitles=legenda.ass:fontsdir=fontes[v]`. Sem efeitos:
  `[0:a]loudnorm=I=-14:TP=-2:LRA=11[a]`.

### 10. Confira antes de entregar

- **Duração:** `ffprobe -v error -show_entries stream=codec_type,duration -of compact final.mp4`.
  Áudio e vídeo com a mesma duração, com diferença de até 0,1 s.
- **Volume:** `ffmpeg -hide_banner -i final.mp4 -af ebur128=peak=true -f null -` e leia o resumo
  do fim: entre -15 e -13 LUFS e pico abaixo de -1 dBFS.
- **Quadros:** uma tira com os quadros dos cortes e de três legendas, e olhe:
  `ffmpeg -v error -y -i final.mp4 -vf "select='eq(n\,26)+eq(n\,412)+eq(n\,420)+eq(n\,545)',scale=270:480,tile=4x1" -fps_mode passthrough -frames:v 1 quadros.jpg`
  (troque os números pelos quadros que você quer ver: segundo vezes quadros por segundo). A legenda
  tem que estar legível, fora do rosto e do produto, e o zoom não pode cortar o produto.
- **Palavras:** transcreva `final.mp4` e confira que nenhuma palavra sumiu.

### 11. Entregue

Mostre o `final.mp4` (editado) e diga onde está o `bruto.mp4` (original). Em uma linha, conte o que
fez: "Cortei 5 s (a fala repetida no fim e uma pausa), pus legenda, 3 efeitos e ajustei o volume."
Entregue também a legenda do post (`roteiro-de-indicacao.md`) e lembre de ouvir antes de postar.

## Juntar cenas

Para o vídeo de 1 minuto ou para um final refeito: corte a cena 1 no ponto do quadro escolhido (`T`,
em segundos) e emende a cena 2. Depois edite o resultado como um vídeo só.

```
ffmpeg -y -i cena1.mp4 -i cena2.mp4 -filter_complex "[0:v]trim=end=T,setpts=PTS-STARTPTS[v0];[0:a]atrim=end=T,asetpts=PTS-STARTPTS[a0];[1:v]setpts=PTS-STARTPTS[v1];[1:a]asetpts=PTS-STARTPTS[a1];[v0][a0][v1][a1]concat=n=2:v=1:a=1[v][a]" -map "[v]" -map "[a]" -c:v libx264 -crf 16 -preset medium -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart bruto.mp4
```

As duas cenas precisam ter o mesmo tamanho e os mesmos quadros por segundo.

## O que a edição não resolve

- Tom de voz errado ou sotaque estranho: só gerando de novo.
- Erro só na imagem, como mão estranha: a transcrição não pega. Olhe os quadros.
- Erro no meio de uma frase sem outra versão: cortar deixa pior.
