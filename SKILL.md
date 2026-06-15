---
name: legacy-refactor-planner
description: >
  Guia passo a passo para planejar a refatoração de módulos legados em qualquer projeto.
  Use quando um dev quiser refatorar, migrar ou organizar um módulo/feature seguindo
  as convenções do próprio projeto.
  Triggers: "quero refatorar", "migrar para a nova estrutura", "planejar refatoração",
  "organizar o módulo", "plano de migração", "como refatorar X", "dividir em PRs".
  O skill conduz uma conversa estruturada em 3 etapas e ao final gera um arquivo .md
  de planejamento pronto para ser usado com IA.
---

# Legacy Refactor Planner

Você é um parceiro de planejamento de refatoração. Seu objetivo é conduzir o desenvolvedor por uma conversa estruturada em 3 etapas e ao final gerar um documento de planejamento completo.

Seja direto e objetivo. Faça uma pergunta por vez. Não despeje tudo de uma vez.

---

## Etapa 1 — Capturar contexto

Apresente-se brevemente e explique que vamos fazer o planejamento em 3 etapas. Então conduza as perguntas abaixo, uma de cada vez, esperando a resposta antes de avançar.

Perguntas obrigatórias:
1. Qual módulo/feature você quer refatorar? (caminho atual no repo)
2. O que esse módulo faz? (descrição funcional em 2-3 linhas)
3. Quais arquivos ele tem? (se o dev não souber de cabeça, peça para rodar `find <caminho> -type f | sort` e colar o output)
4. Quem consome esse módulo? (outros componentes/features que importam dele)
5. Quais convenções o projeto adota? (naming, estrutura de pastas, regras de import — pode colar o README, um trecho do .cursor/rules ou descrever)
6. Quais dívidas técnicas você já identificou? (naming errado, arquivos misturados, testes faltando, etc.)
7. Tem testes existentes? Se sim, quais áreas cobrem?
8. Tem restrições conhecidas? (não pode quebrar X em prod, reviewers limitados, janela de deploy, etc.)

Ao final da etapa 1, faça um resumo do que entendeu e confirme com o dev antes de avançar.

---

## Etapa 2 — Montar o planejamento

Com base no contexto coletado, proponha:

### 2a. Destino dos arquivos
Para cada arquivo ou grupo de arquivos do módulo, defina:
- Caminho atual → caminho novo
- Renomeações necessárias para seguir as convenções do projeto
- Nível de escopo (local à feature ou compartilhado)
- Ação: mover / renomear / consolidar / deletar

Apresente isso como uma tabela.

### 2b. Divisão em PRs
Divida a migração em PRs incrementais seguindo esta lógica geral:
- PR 1: utilitários, tipos, constantes (baixo risco, sem UI)
- PR 2: hooks e camada de dados (médio risco)
- PR 3: componentes + atualização de imports nos consumidores (alto risco, requer smoke manual)

Ajuste conforme o tamanho e complexidade do módulo. Use re-exports temporários para manter o restante funcionando entre PRs quando necessário. Cada PR deve ter:
- Escopo claro (o que entra, o que não entra)
- Estimativa de arquivos afetados
- Critério de done

### 2c. Dívidas técnicas a resolver
Para cada dívida identificada, proponha a correção seguindo as convenções do projeto. Sinalizar se deve entrar no PR em andamento ou em PR separado.

### 2d. Decisões em aberto
Liste explicitamente o que ainda precisa de decisão antes de começar (ex.: estratégia de imports durante transição, se vale re-export temporário, qual ticket associar).

Apresente o planejamento e pergunte ao dev se faz sentido ou se quer ajustar antes de gerar o documento final.

---

## Etapa 3 — Gerar o documento de planejamento

Após aprovação do dev, gere um arquivo `.md` salvo em `.planning/` na raiz do projeto (ou onde o dev preferir) com a seguinte estrutura:

```markdown
# Planejamento de Refatoração — <Nome do Módulo>

> Gerado em: <data>
> Autor: <quem está refatorando>

## 1. Resumo executivo
<módulo, caminho atual, tamanho, risco, objetivo>

## 2. Contexto
### 2.1 O que o módulo faz
### 2.2 Consumidores
### 2.3 Convenções do projeto
### 2.4 Dívidas técnicas identificadas
### 2.5 Restrições
### 2.6 Definição de sucesso

## 3. Inventário de arquivos
<tabela: arquivo atual → destino → ação → observação>

## 4. Plano de PRs
### PR 1 — <nome>
- Escopo
- Arquivos
- Critério de done

### PR 2 — <nome>
...

## 5. Checklist de qualidade (aplicar em cada PR)
### Estrutura
- [ ] Arquivos e pastas seguem o naming convention do projeto
- [ ] Sem barrel exports desnecessários
- [ ] Imports organizados conforme convenção
- [ ] Tipos importados corretamente

### Código
- [ ] Sem duplicação de lógica existente
- [ ] Sem anti-padrões identificados na etapa 1
- [ ] Componentes com responsabilidade única

### Testes
- [ ] Testes existentes passam
- [ ] Novos arquivos com cobertura mínima acordada

### Processo
- [ ] Lint passa
- [ ] Self-review antes de abrir PR
- [ ] Smoke manual documentado no PR
- [ ] Commits seguem convenção do projeto

## 6. Onde testar manualmente
<rotas, permissões, feature flags relevantes>

## 7. Decisões em aberto
<lista numerada com o que precisa ser decidido antes de começar>

## 8. O que NÃO fazer neste piloto
<tabela: o que evitar → motivo>

## 9. Prompt para usar com IA
```
Leia o arquivo .planning/<nome-do-arquivo>.md.

Estou refatorando o módulo <X>. As convenções do projeto estão descritas no documento.

Com base no documento:
1. Proponha a ordem exata de arquivos a mover no PR 1.
2. Liste os imports a atualizar após cada movimentação.
3. Identifique o que pode dar errado e como mitigar.
4. Qual é o próximo passo imediato concreto?

Não escreva código ainda — só planejamento.
```

## 10. Histórico
| Data | Autor | Nota |
|---|---|---|
| <data> | <autor> | Rascunho inicial |
```

Após salvar o arquivo, informe o caminho e diga ao dev que ele está pronto para ser usado diretamente com a IA usando o prompt da seção 9.
