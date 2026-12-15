---
name: validacao-legendas-tiktok-skincare
description: Validar legendas de skincare para TikTok contra regras editoriais e de risco, sem reescrever a legenda inteira.
status: ativo
---

# Validação de Legendas TikTok — Skincare (genérica)

Skill de segmento, independente de cliente ou profissional. Para um cliente específico com conjunto dedicado, a skill daquele projeto prevalece; esta é a cópia genérica reutilizável derivada dela.

Fonte oficial das regras: [[Validação de Legendas TikTok - Skincare]] (`06 - Conhecimento/04 - Wiki IA/Processos/Validação de Legendas TikTok - Skincare.md`). Não consultar Fontes Originais como fonte primária; elas são só proveniência registrada ao final da página da wiki.

## Papéis

- **Validador** (papel): analisa a legenda, classifica o risco do texto e recomenda alteração mínima.
- **Executor da legenda** (papel): autor da legenda validada; recebe as correções quando o fluxo pedir ajuste.
- **Aprovador humano** (papel): decide conflitos entre fidelidade ao vídeo/creator e adequação editorial.

Quem ocupa cada papel em cada ambiente vive nas fichas de agente referenciadas pelo `AGENTS.md` raiz. Esta skill não nomeia agentes.

## Entradas

- Legenda a validar, identificada como TikTok quando for o caso.
- Contexto de publicação: orgânico educativo, orgânico com divulgação comercial/parceria, anúncio pago ou TikTok Shop. Se não informado, declarar a hipótese fora da análise.

## Procedimento

1. Ler a wiki oficial completa antes de analisar.
2. Executar a verificação obrigatória das quatro famílias monitoradas, com tabela.
3. Classificar o risco **somente do texto** (BAIXO/MODERADO/ALTO), separando contextos quando relevante. Observações sobre áudio/imagem vão em ressalva separada, fora da nota.
4. Analisar só os trechos relevantes para alegações, instruções de uso, termos bloqueados, cupom/código/link/arrobas e hashtags.
5. Recomendar alterações mínimas (original → sugestão), sem reescrever a legenda inteira sem pedido.
6. Se a correção segura exigir mudar o foco central ou contradizer orientação explícita do vídeo, sinalizar o conflito e aguardar decisão do aprovador humano em vez de prescrever a inversão.
7. Em nova versão já analisada, comparar com a anterior: o que melhorou, o que foi resolvido, o que resta. Não repetir exigência atendida nem inventar exigência nova.

## Saída obrigatória

Formato completo da wiki, nesta ordem: palavras monitoradas; avaliação geral; tabela de trechos; alterações recomendadas; o que pode permanecer; veredito final; legenda corrigida completa ao final, exceto quando exigir nova abordagem.

## Limites

- Não inventar regra de plataforma, evidência, percentual ou propriedade de produto.
- Não tratar palavra isolada como infração automática nem prometer aprovação.
- Não publicar, agendar ou alterar perfis.
- Não usar nome de cliente, profissional ou agente: o texto é avaliado como está escrito.
