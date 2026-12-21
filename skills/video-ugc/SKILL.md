---
name: video-ugc
description: Gera vídeos UGC realistas com fala em português do Brasil com o Muse Video 2, da Meta, no Higgsfield, e edita o vídeo sozinha, com cortes de erros e pausas, legenda, efeitos e volume. Dois formatos - uma pessoa falando para o celular, no estilo Reels e TikTok, ou um momento real filmado por outra pessoa, como alguém abrindo um presente. Na primeira vez, faz um briefing rápido do produto e de quem compra; depois escreve roteiros que soam como indicação de amiga, nunca como anúncio. Aceita fotos do produto e do personagem. Use quando pedirem um vídeo UGC, um anúncio que não parece anúncio, um depoimento, uma dica, um review, um unboxing, uma reação a um presente, um vídeo de criadora ou de influencer feito com IA, ou a edição de um vídeo UGC. Use também quando citarem Muse Video, Muse 2 ou Higgsfield. A pessoa só descreve o que quer; a skill faz o resto.
---

# Vídeo UGC com IA (Muse Video 2 no Higgsfield)

Quem usa esta skill não escreve prompt. A pessoa diz o que quer numa frase, por exemplo "um vídeo
de uma nutricionista dando uma dica de café da manhã para quem tem pressa", e você faz o resto:
roteiro, prompt, geração, edição e entrega. Fale com ela em português simples, sem termos técnicos.

A ideia que guia tudo: não peça ao modelo uma imagem bonita. Descreva um momento da vida real,
filmado por alguém que estava lá. E a fala é uma pessoa indicando para uma amiga algo que usou, não
um anúncio.

Arquivos de apoio, para ler quando for escrever:
- `references/briefing.md`: as perguntas da primeira vez e onde salvar as respostas.
- `references/diagnostico-do-produto.md`: entender o produto e quem compra antes de cada roteiro.
- `references/roteiro-de-indicacao.md`: ângulo, gancho, promessa, dor, objeção, solução e CTA.
- `references/molde-do-prompt.md`: os moldes dos dois formatos, exemplos e o padrão de cena por
  nicho.
- `references/fala-brasileira.md`: como o criador brasileiro fala e como escrever as falas.
- `references/personagem-e-produto.md`: a folha do personagem e as fotos do personagem e do
  produto.
- `references/edicao.md`: instalar as ferramentas e editar o vídeo pronto. A pasta `edicao/` tem a
  fonte, os efeitos sonoros e o molde da legenda.

## Na primeira vez: o briefing

Se o arquivo `~/.video-ugc/briefing.md` não existir (no Windows,
`%USERPROFILE%\.video-ugc\briefing.md`), faça o briefing antes do primeiro vídeo, seguindo
`briefing.md`: umas 10 perguntas rápidas sobre o produto, quem compra e a marca, uma vez só. Faça
de novo só os blocos do produto quando aparecer um produto sem perfil salvo. O briefing não precisa
do Higgsfield; a conexão abaixo só é necessária na hora de gerar.

## Antes de tudo: o Higgsfield está conectado?

Você precisa das ferramentas do Higgsfield nesta conversa (gerar vídeo e imagem e estimar custo). Se
elas não aparecerem, explique como conectar e pare:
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

## Sempre Brasil

Tudo no vídeo é brasileiro: cidade e bairro, estação do ano, casa, objetos, comida, sons, gírias e
jeito de falar. Quando a ideia vier de um vídeo ou de um roteiro de fora, adapte a situação para o
Brasil. Nunca traduza ao pé da letra.
- As estações são as daqui: dezembro é verão, com calor, ventilador ligado e roupa leve; junho é
  frio no Sul e no Sudeste.
- As datas são as daqui: Dia dos Namorados em 12 de junho, Dia das Mães em maio, Natal no calor,
  festa junina, Black Friday.
- A casa é a daqui: luz branca de LED no teto, ventilador, sofá de tecido, rack com TV, roupa no
  varal, repelente na tomada.
- As falas são as que um brasileiro diria naquela hora, não a frase original traduzida.

## Os dois formatos

| | Criadora falando para o celular | Momento real |
|---|---|---|
| Serve para | dica, review, depoimento, tutorial, achadinho | presente, unboxing, primeira prova, surpresa, reação |
| Quem filma | a própria pessoa, com o celular apoiado ou na mão | outra pessoa, que fica fora do quadro |
| Duração | 30 s | 15 s |
| Vozes | uma | duas: quem aparece e quem filma |
| Falas | 5 blocos com fala e 3 s finais sem fala | 3 blocos com falas curtas, às vezes inacabadas |
| Final | uma ação sem fala | um gesto espontâneo, e a gravação para no meio da vida |

Escolha pelo pedido e pelo diagnóstico (`diagnostico-do-produto.md`). Se ainda não der para saber,
esta é a sua única pergunta.

## Fluxo

1. **Entenda o pedido e o produto.** Tire da frase: formato, assunto ou produto, nicho, quem
   aparece, objetivo (vender, ensinar, contar, opinar, emocionar) e o que o público deve fazer no
   fim. Leia o perfil do produto em `~/.video-ugc/produtos/` e faça o diagnóstico
   (`diagnostico-do-produto.md`): quem compra, a dor, a objeção da vez e o que já foi usado em
   vídeos anteriores. O que faltar, decida você pelo padrão do nicho (`molde-do-prompt.md`). Fora o
   briefing da primeira vez, faça no máximo uma pergunta, e só quando a resposta muda o vídeo. Nunca
   faça questionário.
2. **Junte as referências** (`personagem-e-produto.md`):
   - **Produto:** se ele precisa sair igual ao de verdade, peça as fotos: uma por parte e um close
     por detalhe pequeno (logo, rótulo, gravação). Sem foto, descreva o produto em detalhe no
     prompt.
   - **Personagem:** se a pessoa mandar fotos de quem aparece, use essas fotos. Se não mandar e o
     personagem for aparecer em mais de um vídeo, ou se ela pedir, faça a folha do personagem:
     2 versões no Seedream 5.5 e 2 no GPT Image 2.6. Mostre as 4 com o custo antes e espere a
     escolha.
   - **Pessoa real:** foto de alguém real só entra se for a própria pessoa que pediu ou alguém que
     autorizou. Confirme uma vez.
3. **Escreva o roteiro** seguindo `roteiro-de-indicacao.md` (ângulo, gancho, promessa, dor,
   objeção, solução como indicação, CTA de quem recomenda e revisão), as regras abaixo e os outros
   arquivos de apoio. Escreva também a legenda do post.
4. **Mostre o plano numa mensagem curta e peça o ok**, com o custo:
   - o ângulo e o porquê, em uma linha;
   - quem aparece e, no momento real, quem filma;
   - onde e quando, em uma linha;
   - as falas com os segundos;
   - "15 s (ou 30 s), vertical 9:16, Muse Video 2. Custa X créditos. Posso gerar?"

   Pegue o custo com a ferramenta de estimar custo do Higgsfield, usando os mesmos parâmetros da
   geração. Se a pessoa já disse para gerar direto, não pergunte: gere.
5. **Monte o prompt** com o molde do formato: instruções em inglês e falas em português. Cite cada
   imagem como `@Image1`, `@Image2`... na mesma ordem em que ela entra nas referências: primeiro as
   fotos do produto, por último a folha ou a foto do personagem. Não mostre o prompt, a não ser que
   peçam.
6. **Gere** com a ferramenta de gerar vídeo do Higgsfield:
   - modelo `muse_video_2_0`;
   - `aspect_ratio`: `"9:16"`;
   - `duration`: `30` para a criadora e `15` para o momento real. Sempre informe, porque o padrão
     do modelo é 5 s;
   - `prompt`: o prompt montado;
   - `medias`: as imagens com o papel `image_references`, na ordem das `@Image` (até 20). Use o id
     da imagem enviada (ferramenta de upload) ou da imagem gerada;
   - uma chamada por versão. Para duas versões, faça duas chamadas.

   Se a ferramenta perguntar algo, como pagar com créditos ou com gerações grátis, repasse a
   pergunta à pessoa e siga a resposta dela. Se faltar crédito, diga quanto custa e pare.
7. **Edite.** O vídeo leva de 1 a 4 minutos. Quando ficar pronto, edite seguindo `edicao.md`: corte
   erros, falas repetidas e pausas, ponha legenda e efeitos sonoros e ajuste o volume. Na primeira
   vez, instale as ferramentas. Sem terminal (Claude ou ChatGPT no navegador), ou se a pessoa
   disser que não quer edição, pule este passo.
8. **Entregue** o vídeo editado e o original, ou o link. Diga em uma linha o que cortou e o que
   conferir: voz, boca acompanhando a fala, mãos, produto igual às fotos e os últimos segundos.
   Junte a legenda do post. Depois acrescente o vídeo na tabela "Vídeos feitos" do perfil do
   produto.
9. **Ofereça o próximo passo** em uma linha: outra versão, outro ângulo, uma continuação ou refazer
   o final. Para um resultado bem específico, conte com 2 ou 3 tentativas: o modelo varia de uma
   para outra.

## Regras de realismo (os dois formatos)

O Muse Video 2 aprendeu com uma quantidade enorme de vídeos de gente comum filmando a própria vida.
Quanto mais o prompt parece a descrição de um desses vídeos, mais real fica o resultado.

- **Lugar e momento exatos:** bairro e cidade, dia da semana, hora do dia e mês. Nunca "um
  apartamento aconchegante".
- **Detalhes gastos e específicos:** camiseta desbotada, esmalte descascado, fios soltos, marquinha
  de biquíni, chinelo gasto. Tudo novo e limpo parece falso.
- **Pessoa comum:** nome, idade, origem, cabelo, roupa e 2 ou 3 imperfeições de pele. Nunca "linda"
  ou "modelo". O prompt pede "No beauty filter, no airbrushed skin" ou "Honest unretouched skin".
- **Fundo vivo:** luz comum da casa, 4 ou 5 objetos concretos com cor e material, alguma bagunça de
  verdade, e a frase "Leave the background alive."
- **Falha de câmera específica.** "Câmera tremida" sozinho não funciona. Celular apoiado: treme de
  leve quando ela esbarra no apoio. Celular na mão de outra pessoa: o enquadramento acompanha um
  pouco atrasado, um zoom sai errado, e o foco procura uma vez quando o produto chega perto da
  lente.
- **Ninguém atua.** Ninguém posa nem apresenta o produto como num anúncio. A criadora fala com a
  câmera como fala com uma amiga; no momento real, ninguém olha para a câmera para vender.
- **Som do lugar:** 2 a 4 sons concretos. Termine com "No music. No subtitles, captions, text or
  logos." A trilha, se houver, entra na edição.
- **Forma positiva:** descreva o que deve aparecer, não o que deve faltar. As exceções são a linha
  final do áudio e a frase final do momento real.

## Roteiro da criadora falando para o celular (30 s)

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
- **O CTA de quem recomenda** é curto e fica no bloco 18-24 s, antes do silêncio: "Se você também
  [dor], vale testar." Nunca "compre", "aproveite" ou "comenta QUERO" (`roteiro-de-indicacao.md`).
- **Escreva como se fala:** "pra", "tá", "a gente", "né". Números por extenso.
- **Pronúncia:**
  - Nomes com grafia estrangeira ou rara vão escritos como se pronunciam: "Maicon", não "Maykon".
  - Siglas e palavras em inglês ganham a pronúncia no bloco da pessoa, antes da linha do tempo:
    `She says "UGC" as three letters, "u, gê, cê".` Se a instrução vier depois da fala, o modelo
    pode ler a instrução como fala.

## Roteiro do momento real (15 s)

- **Quem filma fica fora do quadro e também fala.** A voz dele é mais alta e mais perto, porque é
  ele que segura o celular.
- **Três blocos:** 0-4, 4-9 e 9-15 s. Cada um tem uma ação física e uma fala curta entre aspas.
- **Falas curtas**, de 1 a 8 palavras, às vezes inacabadas: "Peraí...", "Tu tá maluco?". De 12 a 25
  palavras no total, somando as duas vozes.
- **Cada fala acontece uma vez, na ordem**, como se a pessoa tivesse acabado de pensar. Peça
  hesitação, respiração e uma fala que começa no fim de uma risada.
- **O produto aparece por uma ação**, não por apresentação: ela gira, abre, descobre, aproxima da
  lente.
- **Termina num gesto espontâneo**, como empurrar o joelho de quem filma, e o celular treme. O
  prompt fecha com "They carry on with what they are doing as recording stops."
- **A cena é o que segura o vídeo até o fim:** uma provocação, uma surpresa, uma reação de verdade.
  O prompt dá o realismo; a ideia da cena é sua.

## Vídeo de 1 minuto (continuação)

Vale para a criadora falando para o celular. Faça a primeira cena de 30 s e depois uma segunda que
continua dela.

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
4. **Junte as duas cenas**, cortando a cena 1 no ponto do quadro, e edite o resultado como um
   vídeo só ("Juntar cenas" em `edicao.md`). Sem terminal, explique que a pessoa junta as cenas na
   edição.

## Se o final bugou

Mesmo com o silêncio no fim, às vezes a última fala sai repetida, embolada ou fora de ordem. Há duas
saídas:

1. **Cortar.** Se o erro está só nos segundos finais, a edição (`edicao.md`) corta antes da fala que
   bugou. Sem terminal, diga em que segundo cortar.
2. **Refazer só o final numa cena de 8 s.**
   - Mesma pessoa e mesmo lugar.
   - A fala que falhou vai logo no começo, de 0 a 5 s, e os 3 s finais ficam sem fala.
   - Referências: o quadro do ponto de corte como `@Image1` ("opens directly on @Image1 and
     continues from that exact moment") e a voz da cena como `@Audio1`.
   - `duration`: `8`.
   - Depois junte a cena nova no ponto de corte ("Juntar cenas" em `edicao.md`). Sem terminal, a
     pessoa junta na edição.

Gerar duas versões do mesmo roteiro também ajuda, porque a fala varia de uma versão para outra.

## O que você não consegue conferir

Você não ouve o vídeo. A transcrição da edição mostra se as palavras saíram, mas não o tom. Diga
para a pessoa ouvir antes de postar e conferir sotaque, voz, boca acompanhando a fala, mãos, objetos
e se o produto saiu igual às fotos. Letra pequena, como um nome gravado ou um rótulo, quase nunca
sai legível.

## Uso responsável

- Nunca recrie o rosto ou a voz de uma pessoa real sem autorização dela.
- A pessoa do vídeo é fictícia: não a apresente como cliente real, não invente números de
  resultado e não prometa o que o produto não comprova.
- Publicidade precisa ser identificável (Código de Defesa do Consumidor, art. 36, e CONAR): em post
  orgânico de marca, a legenda leva "#publi". Em anúncio pago, o "Patrocinado" da plataforma já
  identifica.
- Lembre a pessoa de marcar o vídeo como conteúdo de IA quando a plataforma pedir.
