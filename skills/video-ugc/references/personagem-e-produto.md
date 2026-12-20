# Personagem e produto: as imagens de referência

O Muse Video 2 aceita até 20 imagens de referência e mantém o que vê nelas: rosto, cabelo, roupa e
produto. Sem imagem, ele inventa um rosto "médio", bonito demais, e um produto parecido mas não
igual.

## Ordem e citação no prompt

- Primeiro as fotos do produto, depois a folha ou a foto do personagem.
- Cada imagem vira `@Image1`, `@Image2`... nessa ordem, e o prompt diz o que manter de cada uma:
  - produto: `Keep the [produto] exactly as in @Image1.`
  - detalhe pequeno: `Keep the [detalhe] exactly as in @Image3.`
  - personagem: `[Nome], 24, Brazilian, is the woman in @Image4: same face, eyes, skin, hair and
    [roupa] (ignore the grey studio backdrop and the several views, it is only her reference).`
- Sem a frase "ignore the grey studio backdrop", o vídeo pode trazer o fundo cinza ou a mesma pessoa
  duas vezes.
- Se a plataforma usar outra forma de citar a imagem, troque só as marcações.

## Personagem

### A pessoa mandou fotos

- Use como referência de identidade. A roupa da foto é a roupa do vídeo.
- Se ela quiser outra roupa ou não houver foto de corpo inteiro, faça a folha do personagem a partir
  da foto: a foto entra como referência na geração da folha, e o texto descreve a roupa nova.
- Foto de uma pessoa real só com autorização dela, ou se for a própria pessoa que pediu.

### Folha do personagem

Faça quando não houver foto e o personagem for aparecer em mais de um vídeo, ou quando a pessoa
pedir. A folha é uma imagem só, em fundo cinza, com 4 vistas da mesma pessoa.

1. **Descreva alguém comum**, como uma pessoa sentada do seu lado no ônibus: idade, origem, tipo de
   corpo, tom de pele, pintas, marcas, sobrancelhas, formato do nariz e do queixo, cabelo. Nunca
   "linda", "modelo" ou "influencer".
2. **A roupa da folha é a roupa do vídeo.** O Muse mantém o rosto e a roupa. Para outra roupa, outra
   folha, feita com a folha anterior como referência para o rosto não mudar (veja o exemplo).
3. **Gere 4 versões:** 2 no Seedream 5.5 e 2 no GPT Image 2.6, com o mesmo texto. Não use outros
   modelos para a folha.
   - Seedream 5.5: modelo `seedream_5_5`, `aspect_ratio` `"16:9"`, `resolution` `"2k"`,
     `count` 2.
   - GPT Image 2.6: modelo `gpt_image_2_6`, `aspect_ratio` `"16:9"`, `resolution` `"2k"`,
     `quality` `"high"`, `count` 2.
   - `use_case`: `"characters"`.
   - Estime o custo dos dois antes e mostre junto do plano.
   - Se a conta não puder usar um dos dois (sem créditos e fora do teste grátis), diga qual e
     pergunte se faz as 2 versões dele em outro modelo que a conta libere, como o Muse Image 2.0.
   - Se a conexão recusar uma geração que o site do Higgsfield mostra como grátis, a pessoa pode
     gerar no site com o mesmo texto e mandar a imagem escolhida.
4. **Mostre as 4 e espere a escolha.** Confira antes: a idade parece a certa? As 4 vistas são da
   mesma pessoa? O corpo aparece inteiro, da cabeça aos pés? Se uma versão errar nisso, diga qual.
5. **Guarde o id da folha escolhida** e use nos próximos vídeos com o mesmo personagem.

Molde do texto da folha (em inglês):

```
Character reference sheet: one photograph on a seamless mid-grey studio backdrop, 16:9. Four views of the same [young woman / young man] side by side. LEFT: a head-and-shoulders close-up portrait, facing the camera. Then three full-length views at the same scale, [her/his] whole body from hair to feet in frame: facing the camera, in right profile, and from the back. Arms relaxed at [her/his] sides, standing straight, a soft neutral expression. THE [WOMAN/MAN]: [idade por extenso] years old, Brazilian from [cidade], ordinary-looking, [tipo de corpo], [tom de pele], [2 ou 3 marcas: pintas, espinhas, marquinha de sol, vermelhidão], [olhos], [sobrancelhas], [nariz], [lábios], [queixo]. [Cabelo, com fios soltos e frizz]. [Roupa do vídeo, gasta: desbotada, com bolinhas, uma mancha]. [Acessórios e unhas]. [Maquiagem ou "No makeup"]. PHOTOGRAPHY: shot on a medium-format camera, 85 mm at f/5.6 for the portrait, 50 mm at f/8 for the full-length views; soft, even light from a large softbox, a soft natural shadow under [her/his] feet. Real skin: visible pores, fine facial hair, small marks, natural redness; never airbrushed, never waxy, never plastic. Fabric with real creases, pilling and wear. Natural colour, restrained saturation. No text, no labels, no logos, no watermark.
```

Exemplo, a Carol do molde do momento real. A primeira folha saiu de pijama:

```
Character reference sheet: one photograph on a seamless mid-grey studio backdrop, 16:9. Four views of the same young woman side by side. LEFT: a head-and-shoulders close-up portrait, facing the camera. Then three full-length views at the same scale, her whole body from hair to feet in frame: facing the camera, in right profile, and from the back. Arms relaxed at her sides, standing straight, a soft neutral expression. THE WOMAN: twenty-four years old, Brazilian from Rio de Janeiro, ordinary-looking, average build with soft arms, light-brown skin with warm undertones, a faint bikini tan line on her shoulders, a few small moles on her neck, faint acne marks along her jaw, a little shine on her forehead, dark-brown eyes, thick natural slightly uneven eyebrows, a wide soft nose, full lips, a rounded jaw. Dark-brown curly hair piled in a messy high bun with a faded pink scrunchie, frizz, loose curls around the face and baby hairs at the hairline. A faded oversized lilac cotton t-shirt with a cracked, unreadable print and a small stain near the hem, loose grey cotton pajama shorts, worn black rubber flip-flops. Small thin gold hoop earrings, chipped red nail polish on her fingers and toes, a black hair tie on her left wrist. No makeup. PHOTOGRAPHY: shot on a medium-format camera, 85 mm at f/5.6 for the portrait, 50 mm at f/8 for the full-length views; soft, even light from a large softbox, a soft natural shadow under her feet. Real skin: visible pores, fine facial hair, small marks, natural redness; never airbrushed, never waxy, never plastic. Fabric with real creases, pilling and wear. Natural colour, restrained saturation. No text, no labels, no logos, no watermark.
```

Para o vídeo, ela precisava estar arrumada para a ceia de Natal. A folha de pijama entrou como
referência na geração, e o texto manteve só o rosto e descreveu a roupa nova:

```
Character reference sheet of the same woman as in the reference image: same face, eyes, eyebrows, nose, lips, jaw, skin tone, moles and skin marks, same dark-brown curly hair. Keep only her identity from the reference; the outfit is new. One photograph on a seamless mid-grey studio backdrop, 16:9. Four views side by side. LEFT: a head-and-shoulders close-up portrait, facing the camera. Then three full-length views at the same scale, her whole body from hair to feet in frame: facing the camera, in right profile, and from the back. Arms relaxed at her sides, standing straight, a soft neutral expression. She is still an ordinary-looking 24-year-old Brazilian woman from Rio de Janeiro, not a model, now dressed up for Christmas Eve dinner on a hot night: a beautiful long red viscose dress with thin straps, a soft V neckline and a flowing ankle-length skirt with a small side slit, light fabric with a few real creases from sitting. Thin gold flat sandals. Small thin gold hoop earrings, no necklace, freshly painted red nails, a black hair tie on her left wrist. Her curly hair is down now, defined curls with a little frizz, falling past her shoulders, side parting. Light everyday makeup: a little mascara and tinted lip balm. A faint bikini tan line on her shoulders under the straps. PHOTOGRAPHY: shot on a medium-format camera, 85 mm at f/5.6 for the portrait, 50 mm at f/8 for the full-length views; soft, even light from a large softbox, a soft natural shadow under her feet. Real skin: visible pores, fine facial hair, small marks, natural redness; never airbrushed, never waxy, never plastic. Natural colour, restrained saturation. No text, no labels, no logos, no watermark.
```

## Produto

### A pessoa tem fotos do produto

- **Uma foto para cada parte que precisa sair fiel:** o produto fechado, o produto aberto, a
  embalagem.
- **Um close para cada detalhe pequeno:** logo, rótulo, gravação, pingente, botão. Sem o close, o
  modelo simplifica o detalhe no meio do vídeo.
- A foto da página do produto serve. Fundo limpo é melhor, mas não é obrigatório.
- Avise: letra pequena quase nunca sai legível no vídeo. Se o texto precisa ser lido, ele merece um
  momento perto da lente, e mesmo assim pode falhar.

### Não há foto (produto de exemplo ou inventado)

- Gere as fotos no mesmo modelo de imagem, como fotos de loja on-line: fundo branco, luz de estúdio
  suave, textura real, "No text, no labels, no logos" quando não houver marca.
- Gere primeiro o produto fechado. As outras fotos (aberto, close) usam a primeira como referência,
  para sair o mesmo objeto.
- Diga à pessoa que o produto é inventado e não o apresente como um produto que existe.
