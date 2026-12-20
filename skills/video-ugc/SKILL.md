---
name: video-ugc
description: Gera vídeos UGC realistas com fala em português (uma pessoa falando para o celular, no estilo Reels e TikTok) com o Muse Video 2, da Meta, direto no Higgsfield. Use quando pedirem um vídeo UGC, um anúncio que não parece anúncio, um depoimento, uma dica, um review, um vídeo "de criadora" ou "de influencer" feito com IA, ou um vídeo vertical de alguém falando sobre um produto, serviço ou assunto de qualquer nicho. Use também quando citarem Muse Video, Muse 2 ou Higgsfield. A pessoa só descreve o que quer; a skill escreve o roteiro, monta o prompt e gera o vídeo.
---

# Vídeo UGC com IA (Muse Video 2 no Higgsfield)

Quem usa esta skill não escreve prompt. A pessoa diz o que quer numa frase, por exemplo "um vídeo
de uma nutricionista dando uma dica de café da manhã para quem tem pressa", e você faz o resto:
roteiro, prompt, geração e entrega. Fale com ela em português simples, sem termos técnicos.

Arquivos de apoio, para ler quando for escrever o roteiro:
- `references/molde-do-prompt.md`: o molde do prompt, dois exemplos e o padrão de cena por nicho.
- `references/fala-brasileira.md`: como o criador brasileiro fala e como escrever as falas.

## Antes de tudo: o Higgsfield está conectado?

Você precisa das ferramentas do Higgsfield nesta conversa (gerar vídeo e estimar custo). Se elas não
aparecerem, explique como conectar e pare:
- **Claude:** Personalizar → Plugins (ou claude.ai/customize/connectors) → Adicionar → Adicionar
  conector personalizado. Em URL do servidor, cole `https://mcp.higgsfield.ai/mcp` e clique em
  Continuar. No nome, escreva Higgsfield e clique em Adicionar. Clique em Conectar e, na tela do
  Higgsfield, em Continuar para entrar na conta. Depois ative o conector na conversa.
- **Codex (app do ChatGPT para computador):** Configurações → MCP servers → Add server. Nome:
  Higgsfield. Tipo: Streamable HTTP. URL: `https://mcp.higgsfield.ai/mcp`. Salve, clique em
  Restart e depois em Authenticate para entrar na conta do Higgsfield. No terminal:
  `codex mcp add higgsfield --url https://mcp.higgsfield.ai/mcp` e depois
  `codex mcp login higgsfield`. Caminho mais curto: em chatgpt.com/plugins, busque Higgsfield,
  clique em Instalar plugin e, na tela do Higgsfield, em Continuar para entrar na conta. O plugin
  também aparece no Codex, no app para computador e no terminal (`/plugins`).
- **ChatGPT (chat):** abra higgsfield.ai/mcp e clique em "Add Higgsfield plugin".

Não tente gerar por outro caminho e nunca peça senha ou chave de API.

## Fluxo

1. **Entenda o pedido.** Tire da frase: assunto ou produto, nicho, quem fala, objetivo (vender,
   ensinar, contar, opinar) e o que o público deve fazer no fim. O que faltar, decida você pelo
   padrão do nicho (`molde-do-prompt.md`). Faça no máximo uma pergunta, e só quando a resposta muda
   o vídeo, como o nome do produto que aparece na mão. Nunca faça questionário.
2. **Escreva o roteiro** com as regras abaixo e os dois arquivos de apoio.
3. **Mostre o plano numa mensagem curta e peça o ok**, com o custo:
   - quem fala, em uma linha, e onde, em outra;
   - as falas com os segundos;
   - "30 s, vertical 9:16, Muse Video 2. Custa X créditos. Posso gerar?"

   Pegue o custo com a ferramenta de estimar custo do Higgsfield, usando os mesmos parâmetros da
   geração. Se a pessoa já disse para gerar direto, não pergunte: gere.
4. **Monte o prompt** com o molde: instruções em inglês e falas em português. Não mostre o prompt,
   a não ser que peçam.
5. **Gere** com a ferramenta de gerar vídeo do Higgsfield:
   - modelo `muse_video_2_0`;
   - `aspect_ratio`: `"9:16"`;
   - `duration`: `30`. Sempre informe, porque o padrão do modelo é 5 s;
   - `prompt`: o prompt montado;
   - uma chamada por versão. Para duas versões, faça duas chamadas.

   Se a ferramenta perguntar algo, como pagar com créditos ou com gerações grátis, repasse a
   pergunta à pessoa e siga a resposta dela.
6. **Entregue.** O vídeo leva de 1 a 4 minutos. Quando ficar pronto, mostre o vídeo ou o link e diga
   em uma linha o que conferir: voz, boca acompanhando a fala, mãos e os últimos segundos.
7. **Ofereça o próximo passo** em uma linha: outra versão, uma continuação para chegar a 1 minuto ou
   refazer o final.

## Regras do roteiro

O Muse Video 2 aprendeu com uma quantidade enorme de vídeos de gente comum falando para o celular.
Quanto mais o prompt parece a descrição de um desses vídeos, mais real fica o resultado.

- **Uma cena de 30 s, um plano só, sem cortes**, com o celular apoiado ou na mão.
- **Cinco blocos com fala e um final sem fala:** 0-5, 5-11, 11-18, 18-24 e 24-27 s, depois 27-30 s
  só com ação. Cada bloco diz o que a pessoa faz e traz a fala exata entre aspas.
- **De 60 a 72 palavras faladas no total**, em frases inteiras de 10 a 15 palavras, uma fala por
  bloco. O último bloco com fala tem uma frase curta só.
- **Gancho na primeira fala, no segundo zero.** Nada de "oi, gente" e nada de se apresentar antes.
- **O que não pode sair errado vai nos primeiros 20 s:** o nome do produto, o preço e a frase
  principal.
- **Os últimos 3 s ficam sem fala**, só com ação: ela sorri, guarda o produto ou olha para a lente.
  O fim de uma cena de 30 s é onde a fala mais falha, e assim sobra o que cortar na edição.
- **O pedido final** (comentar, seguir, link) é curto e fica no bloco 18-24 s, antes do silêncio.
- **Escreva como se fala:** "pra", "tá", "a gente", "né". Números por extenso.
- **Pronúncia:**
  - Nomes com grafia estrangeira ou rara vão escritos como se pronunciam: "Maicon", não "Maykon".
  - Siglas e palavras em inglês ganham a pronúncia no bloco da pessoa, antes da linha do tempo:
    `She says "UGC" as three letters, "u, gê, cê".` Se a instrução vier depois da fala, o modelo
    pode ler a instrução como fala.
- **A pessoa** tem nome, idade, origem, cabelo, roupa e 2 ou 3 imperfeições de pele, e o prompt pede
  "No beauty filter, no airbrushed skin".
- **O lugar** é vivido, com 4 ou 5 objetos concretos, luz real e a linha de câmera de celular.
- **Áudio:** só a voz e 2 ou 3 sons do lugar. Termine sempre com "No music. No subtitles,
  captions, text or logos." A trilha, se houver, entra na edição.
- **Forma positiva:** descreva o que deve aparecer, não o que deve faltar. A única exceção é a linha
  final do áudio.

## Vídeo de 1 minuto (continuação)

Faça a primeira cena de 30 s e depois uma segunda que continua dela.

1. **Pegue o último quadro bom da cena 1 e de 10 a 12 s da voz**, um trecho sem outros sons fortes.
   - Com terminal (Claude Code ou Codex):
     `ffmpeg -sseof -0.5 -i cena1.mp4 -frames:v 1 quadro.jpg` e
     `ffmpeg -ss 3 -t 11 -i cena1.mp4 -vn voz.wav`.
   - Sem terminal: peça para a pessoa mandar um print do fim do vídeo e use só a imagem.
2. **Suba os arquivos** com a ferramenta de upload do Higgsfield e use os ids como referência:
   - a imagem com o papel `image_references`;
   - o áudio com o papel `audio_references`.
3. **No prompt da cena 2**, mantenha pessoa, roupa, lugar e luz iguais e inclua estas duas frases:
   - "The video opens directly on @Image1 and continues from that exact moment."
   - "She speaks Brazilian Portuguese with the voice of @Audio1."
4. **Explique a montagem:** a pessoa junta as duas cenas na edição, cortando no ponto do quadro.

## Se o final bugou

Mesmo com o silêncio no fim, às vezes a última fala sai repetida, embolada ou fora de ordem. Há duas
saídas:

1. **Cortar.** Se o erro está só nos segundos finais, diga em que segundo cortar na edição: antes da
   fala que bugou.
2. **Refazer só o final numa cena de 8 s.**
   - Mesma pessoa e mesmo lugar.
   - A fala que falhou vai logo no começo, de 0 a 5 s, e os 3 s finais ficam sem fala.
   - Referências: o quadro do ponto de corte como `@Image1` ("opens directly on @Image1 and
     continues from that exact moment") e a voz da cena como `@Audio1`.
   - `duration`: `8`.
   - Depois a pessoa junta a cena nova na edição.

Gerar duas versões do mesmo roteiro também ajuda, porque a fala varia de uma versão para outra.

## O que você não consegue conferir

Você não ouve o vídeo. Diga para a pessoa ouvir antes de postar e conferir sotaque, voz, boca
acompanhando a fala, mãos e objetos.

## Uso responsável

- Nunca recrie o rosto ou a voz de uma pessoa real sem autorização dela.
- A pessoa do vídeo é fictícia: não a apresente como cliente real e não prometa resultado que o
  produto não comprova.
- Lembre a pessoa de marcar o vídeo como conteúdo de IA quando a plataforma pedir.
