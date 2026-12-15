---
name: seguranca-aplicacoes-web
description: Planejar, implementar e revisar aplicações web comerciais com escala, usando gates de segurança para segredos, autenticação, autorização, entrada, integrações, dependências, deploy e recuperação.
metadata:
  short-description: Gates de segurança para aplicações web
---

# Segurança de Aplicações Web

Use esta skill quando a tarefa envolver criar, alterar, revisar ou publicar uma aplicação web comercial, API, dashboard autenticado, integração com Supabase, webhooks, rotas administrativas ou infraestrutura de deploy.

## Fonte obrigatória

Leia [[Playbook de Segurança para Aplicações Web]] antes de implementar ou aprovar mudanças. O playbook contém a matriz de aplicabilidade, os critérios de bloqueio, as evidências exigidas e as fontes técnicas.

## Regras de operação

- Não coloque chaves secretas no frontend, no repositório, em exemplos públicos ou em logs.
- Trate autenticação e autorização separadamente. Toda rota privada precisa autenticar e autorizar o recurso; rotas públicas devem ser explicitamente listadas.
- Se usar Supabase, habilite RLS nas tabelas expostas e escreva/teste políticas. Chaves secretas ou `service_role` ficam somente no backend; a chave publicável só é aceitável com RLS e menor privilégio.
- Valide entradas no servidor com esquema, tipo, tamanho, formato e limites. Validação no cliente é complementar.
- Proteja APIs e fluxos sensíveis com rate limiting, respostas genéricas e logs sem segredos.
- Para webhooks, valide assinatura antes de processar, proteja contra replay, imponha limite de corpo, use idempotência e não retorne stack traces.
- Use HTTPS em produção, CORS restrito às origens necessárias e rotas administrativas com autenticação forte e autorização explícita.
- Faça `npm audit` e revisão de dependências antes do deploy; registre exceções e riscos aceitos.
- Exija links de recuperação com expiração, rotação/revogação e uso único quando aplicável.
- Exija 2FA nas contas críticas de GitHub e Vercel e mantenha códigos de recuperação protegidos.
- Para dados persistentes, defina backup diário, retenção, monitoramento e teste de restauração. Backup não testado é uma hipótese, não uma garantia.

## Fluxo

1. Classificar o projeto: público, autenticado, multiusuário, multi-tenant, administrativo, com pagamentos, dados sensíveis ou webhooks.
2. Marcar cada controle do playbook como `aplicável`, `não aplicável` ou `pendente`.
3. Implementar controles críticos antes de features dependentes.
4. Produzir evidência verificável para cada controle aplicável.
5. Bloquear deploy se houver item crítico pendente, segredo exposto, rota administrativa desprotegida, RLS ausente em tabela exposta, webhook sem assinatura ou backup sem restauração testada.
6. Registrar exceções, risco residual, responsável e prazo de correção.

## Entrega mínima

- Escopo e ameaças relevantes.
- Matriz de controles aplicáveis.
- Evidências e testes executados.
- Itens pendentes e risco residual.
- Decisão: pronto, pronto com risco aceito ou bloqueado.

Esta skill não autoriza conexão com serviços externos, deploy ou alteração de infraestrutura. Essas ações continuam dependendo do escopo e da aprovação do usuário.

