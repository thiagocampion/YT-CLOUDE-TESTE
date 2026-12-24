---
name: strategy
description: Monta um plano para atingir um objetivo, com prioridades, etapas, prazos, recursos e métricas.
argument-hint: "[objetivo, prazo, orçamento, equipe]"
disable-model-invocation: true
---

Monte uma estratégia para: $ARGUMENTS

Se faltar o objetivo, pergunte. Se faltarem prazo, orçamento ou tamanho da equipe, siga com suposições razoáveis e deixe-as visíveis no início, para o usuário corrigir.

Responda em português do Brasil:

1. **Objetivo e ponto de partida**: o resultado esperado, em termos que dê para medir, e as suposições usadas.
2. **Aposta principal**: o caminho recomendado, por que ele e o que fica de fora por enquanto.
3. **Etapas**: tabela com ação, responsável, prazo, recurso necessário e sinal de que terminou.
4. **Métricas**: poucas, cada uma com meta e frequência de acompanhamento.
5. **Riscos**: os que podem derrubar o plano, e o que fazer se acontecerem.
6. **Primeira ação**: algo que dê para começar hoje.

O plano precisa caber nos recursos informados. Prazos são para pessoas executando o trabalho. Identifique metas numéricas sem dados de base como estimativas.
