# video-ugc

Uma skill que faz vídeos UGC realistas com IA, falados em português do Brasil, em dois formatos:
uma pessoa falando para o celular, no jeito de Reels e TikTok, ou um momento real filmado por outra
pessoa, como alguém abrindo um presente. Você diz o que quer numa frase, e o Claude ou o Codex
escreve o roteiro, monta o prompt, gera o vídeo no Higgsfield com o modelo Muse Video 2 e edita:
corta erros e pausas, põe legenda, efeitos sonoros e o volume certo para Reels e TikTok.

Na primeira vez, a skill faz umas 10 perguntas rápidas sobre o seu produto e sobre quem compra, e
guarda as respostas. Com isso, os roteiros falam com o seu público e soam como uma pessoa indicando
algo que usou, nunca como anúncio.

Pode mandar fotos do produto e do personagem para eles saírem iguais no vídeo. Sem foto do
personagem, a skill cria uma folha de referência dele em 4 versões para você escolher.

Você não precisa escrever prompt. Exemplo de pedido:

> Faz um vídeo de uma nutricionista dando uma dica de café da manhã para quem tem pressa.

## O que você precisa

- **Claude Code** (no app do Claude para computador, planos Pro e acima) **ou Codex** (no app do
  ChatGPT para computador, em todos os planos do ChatGPT).
- **Uma conta no Higgsfield com créditos.** Hoje, um vídeo de 30 s custa 30 créditos, um de 15 s
  custa 15, e as 4 versões da folha do personagem custam 5,5. A skill mostra o custo e pede o seu
  ok antes de gerar.
- **Para a edição automática:** Claude Code ou Codex, que rodam comandos no seu computador. No chat
  do Claude ou do ChatGPT pelo navegador, o vídeo sai sem edição. Veja a seção 4.

## 1. Instale a skill

### No Claude Code ou no Codex

Copie o link deste repositório, cole no chat e peça:

> Instala a skill deste link: https://github.com/kaikgregorio/video-ugc

A IA segue as instruções da seção "Para a IA que recebeu este link", logo abaixo.

No Claude Code pelo terminal, também dá para instalar como plugin:

```
/plugin marketplace add kaikgregorio/video-ugc
```

```
/plugin install video-ugc@video-ugc
```

### No chat do Claude

1. Em Configurações → Capacidades, ative "Criar e editar arquivos".
2. Baixe o arquivo [`video-ugc.zip`](https://github.com/kaikgregorio/video-ugc/raw/main/video-ugc.zip).
3. Abra Plugins na barra lateral, clique em Adicionar e envie o arquivo.

### Para a IA que recebeu este link

A pessoa pediu para instalar esta skill. Faça assim:

1. Escolha a pasta de skills de quem você é:
   - **Claude Code:** `~/.claude/skills` (no Windows, `$HOME\.claude\skills`).
   - **Codex:** `~/.agents/skills` (no Windows, `$HOME\.agents\skills`).
2. Baixe o arquivo da skill e extraia nessa pasta. A pasta `video-ugc` já vem dentro do ZIP. Troque
   `PASTA` pela pasta do item 1.
   - Mac e Linux:
     `curl -fsSL -o /tmp/video-ugc.zip https://github.com/kaikgregorio/video-ugc/raw/main/video-ugc.zip && mkdir -p PASTA && unzip -o /tmp/video-ugc.zip -d PASTA`
   - Windows (PowerShell):
     `Invoke-WebRequest https://github.com/kaikgregorio/video-ugc/raw/main/video-ugc.zip -OutFile $env:TEMP\video-ugc.zip; New-Item -ItemType Directory -Force PASTA | Out-Null; Expand-Archive -Force $env:TEMP\video-ugc.zip PASTA`
3. Confira se o arquivo `PASTA/video-ugc/SKILL.md` existe.
4. Diga à pessoa que a skill está instalada. Se ela não aparecer, a pessoa abre uma conversa nova.
5. Veja se as ferramentas do Higgsfield estão disponíveis nesta conversa. Se não estiverem,
   explique o passo 2 deste README (conectar o Higgsfield).
6. Diga à pessoa como começar: numa conversa nova, escrever "Vamos fazer meu primeiro vídeo UGC".
   Na primeira vez, a skill faz umas perguntas rápidas sobre o produto e quem compra.

## 2. Conecte o Higgsfield

**Claude:** Personalizar → Plugins (ou [claude.ai/customize/connectors](https://claude.ai/customize/connectors)) → Adicionar → Adicionar conector personalizado.

- URL do servidor: `https://mcp.higgsfield.ai/mcp`, depois clique em Continuar
- Nome: `Higgsfield`, depois clique em Adicionar

Clique em Conectar e, na tela do Higgsfield, em Continuar para entrar na sua conta. Não precisa de chave de API.

**Codex (app do ChatGPT para computador):** Configurações → MCP servers → Add server.

- Nome: `Higgsfield`
- Tipo: Streamable HTTP
- URL: `https://mcp.higgsfield.ai/mcp`

Salve, clique em Restart e depois em Authenticate para entrar na sua conta do Higgsfield.

No Codex pelo terminal:

```
codex mcp add higgsfield --url https://mcp.higgsfield.ai/mcp
```

```
codex mcp login higgsfield
```

**Caminho mais curto:** abra [chatgpt.com/plugins](https://chatgpt.com/plugins), busque Higgsfield, clique em Instalar plugin e, na tela do Higgsfield, em Continuar para entrar na sua conta. O plugin também aparece no Codex, no app para computador e no terminal (`/plugins`).

## 3. Peça o vídeo

Para começar, escreva no chat: "Vamos fazer meu primeiro vídeo UGC". A skill:

1. na primeira vez, pergunta sobre o produto, quem compra e a sua marca, e guarda as respostas;
2. entende o pedido, escolhe o ângulo e o formato e completa o que faltar pelo padrão do seu nicho;
3. usa as fotos que você mandar do produto e do personagem, ou cria a folha do personagem;
4. mostra o ângulo, quem aparece, onde, as falas e o custo, e pede o seu ok;
5. gera o vídeo vertical no Muse Video 2: 30 s com uma pessoa falando para o celular, ou 15 s no
   momento real;
6. edita o vídeo, quando a conversa tem terminal;
7. entrega o vídeo editado e o original, a legenda do post e o que conferir antes de postar.

Para adaptar ao seu nicho, diga no pedido quem fala, para quem e o que quer que o público faça no
fim. Exemplos:

- "Uma personal de 30 anos mostrando o erro mais comum no agachamento, para iniciantes."
- "Um review do meu sérum de vitamina C, falando que dura 3 meses e custa 89 reais."
- "Uma mãe contando o truque que fez o filho dormir mais cedo, como quem indica para outra mãe."
- "Uma menina abrindo o presente de Natal que o namorado deu, com ele filmando." (mande as fotos do
  produto junto)

## 4. Edição automática

Quando o vídeo fica pronto, a skill corta erros, falas repetidas e pausas, põe legenda com a fonte
Poppins, alguns efeitos sonoros discretos e deixa o volume no padrão do Reels e do TikTok. Leva cerca
de um minuto. Você recebe o vídeo editado e o original.

Na primeira vez, a skill instala ferramentas gratuitas numa pasta só sua (`.video-ugc`, na sua pasta
de usuário). Você só aprova os comandos; ninguém pede senha.

| Ferramenta | Para quê | Tamanho |
|---|---|---|
| FFmpeg | cortes, zoom, legenda, efeitos e volume | 80 a 150 MB |
| auto-editor | transcrever a fala com o tempo de cada palavra | 30 a 45 MB |
| Modelo de fala Whisper | transcrição; o Mac com macOS 26 ou mais novo não precisa | 466 MB |

O que pode travar a instalação:
- **Windows sem o `winget`** (Windows 10 antigo) ou antivírus bloqueando o download.
- **Computador da empresa** que não deixa instalar programas.
- **Mac com chip Intel:** as versões novas do auto-editor são só para os chips da Apple. Com o
  Homebrew instalado, funciona com `brew install auto-editor`.

Se travar, a skill avisa e entrega o vídeo sem edição.

Os efeitos sonoros são de domínio público (CC0) e a fonte Poppins é de licença aberta (SIL OFL). Os
créditos estão em `skills/video-ugc/edicao/CREDITOS.md`.

## Uso responsável

Não recrie o rosto ou a voz de pessoas reais sem autorização, não apresente a pessoa do vídeo como
cliente real e não invente números de resultado. Em post orgânico de marca, use "#publi" na
legenda. Marque o vídeo como conteúdo de IA quando a plataforma pedir.
