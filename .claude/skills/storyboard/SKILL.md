---
name: storyboard
description: Divide um vídeo em cenas, com duração, imagem, ação, câmera, áudio e texto na tela.
argument-hint: "[ideia ou roteiro, duração, formato, ferramenta]"
disable-model-invocation: true
---

Crie o storyboard de: $ARGUMENTS

Se faltar a ideia, pergunte. Se faltarem duração ou formato, use 30 segundos em 9:16 e avise.

Responda em português do Brasil:

1. **Conceito**: a ideia do vídeo em uma frase, com duração total e formato.
2. **Cenas**: tabela com número, tempo (início–fim), imagem, ação, câmera, áudio ou fala e texto na tela.
3. **Continuidade**: o que precisa permanecer igual entre as cenas (personagem, roupa, produto, luz, paleta).

As durações devem somar o total pedido, e as falas precisam caber no tempo da cena em ritmo natural. Os primeiros segundos têm que dar um motivo para continuar assistindo.

Se o usuário citar uma ferramenta de geração de vídeo ou pedir prompts, acrescente um prompt por cena que funcione sozinho, repetindo a descrição do personagem e do cenário, porque cada cena costuma ser gerada separadamente. Respeite a duração por clipe da ferramenta, se for conhecida.
