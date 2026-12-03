---
name: code-review
description: "Executa code reviews objetivos e pragmáticos focados em bugs reais, regressões, segurança, contratos quebrados e manutenibilidade prática. Classifica apenas por risco real (BLOQUEANTE, IMPORTANTE, OPCIONAL), respeitando os padrões existentes do repositório e evitando overengineering. Ativar quando o usuário pedir code review (ex: 'code review', 'faça o review', 'revise o código', 'analise essa branch/pr')."
---

# Code Review Skill

Executa code reviews **objetivos, cirúrgicos e orientados a risco real**, como um engenheiro sênior revisando um PR para merge — não como um linter humano.

> [!IMPORTANT]
> **Princípios Inegociáveis:**
>
> 1. **Zero Fluff:** Não liste elogios nem pontos positivos. Vá direto ao que precisa de atenção.
> 2. **Respeite o Repositório (Brownfield-First):** Avalie o código dentro das convenções, stack e maturidade _já existentes_ no projeto. Nunca sugira migrar arquitetura, adicionar ferramentas novas ou "configurar suíte de testes" no meio de um PR de feature.
> 3. **Simplicidade acima de Dogmatismo:**
>    - **Não imponha limite arbitrário de linhas** para funções ou componentes. Só sugira extração se houver complexidade real que dificulta entender ou corrigir um bug.
>    - **Regra dos 3 (Anti-abstração prematura):** Não peça para abstrair código duplicado que aparece em apenas 2 lugares simples, a menos que contenha regra de negócio crítica com alto risco de divergência.
>    - **Sugestões mínimas:** Sempre proponha a correção mais simples e localizada possível, sem reescrever código saudável ao redor.
>    - **Precedência no Review:** Em code reviews, estes princípios prevalecem sobre regras estilísticas, limites de linhas ou exigências dogmáticas de outras skills (como `coding-standards`).
> 4. **Não substitua Linters:** Ignore formatação, imports mortos triviais, estilo de nomenclatura subjetivo ou preferências estéticas que não causam confusão real.
> 5. **Somente Leitura no Git:** Se o review for de outra branch, **NUNCA** execute `git checkout` ou `git switch`. Use apenas `git diff`, `git show`, `git log` e `git status`.

---

## Fluxo de Execução

### Passo 1 — Identificação do Alvo

1. **Se o alvo estiver claro no prompt** (branch, PR, arquivos, alterações locais): avance direto para o Passo 2.
2. **Se não estiver claro**, pergunte antes de analisar:
   - **Opção 1:** Alterações locais não commitadas / staged (`git diff` / `git diff --staged`).
   - **Opção 2:** Commits da branch atual contra a base (`origin/stage` ou `origin/main`).
   - **Opção 3:** Uma branch específica (solicitar nome).

---

### Passo 2 — Coleta de Diffs e Contexto

Colete o diff em modo somente leitura e verifique a working tree (`git status --short`) tanto para detectar sujeira acidental quanto para inspecionar arquivos novos (`??`) ainda não incluídos no `git diff HEAD`:

```bash
# Outra branch
git merge-base <branch-alvo> origin/stage
git diff --stat <base>..<branch-alvo>
git diff <base>..<branch-alvo>

# Branch atual
git diff origin/stage...HEAD
# Ou local
git diff HEAD
```

Leia arquivos relacionados fora do diff **apenas quando necessário** para rastrear efeitos colaterais reais (ex.: providers, interceptors, rotas, contratos de API).

---

### Passo 3 — O que Auditar (em ordem de prioridade)

1. **Corretude, Contratos e Fluxo (Prioridade Máxima):**
   - Bugs lógicos, race conditions, estados travados (ex.: loading infinito, modal órfão), ordem incorreta de operações síncronas/assíncronas.
   - Edge cases prováveis: valores nulos/vazios, parâmetros de URL malformados, falhas de rede/SDK sem fallback, regressões em estados vazios/404, comportamentos específicos de plataforma (iOS/Safari, Android).
   - Contratos entre camadas e tipagem em fronteiras: códigos de erro, schemas, rotas, cookies ou storage inconsistentes entre frontend e backend; `any`, casts inseguros (`as ...`) ou `@ts-ignore` mascarando risco real em payloads externos ou contratos públicos.
   - Backend e persistência (quando aplicável): migrações de banco destrutivas, irreversíveis ou com lock perigoso; falta de idempotência em operações sujeitas a retry/duplicação.
2. **Segurança, Dados e Higiene de Commit:**
   - Autenticação e autorização (rotas sem proteção, checagem de permissão ausente, IDOR), exposição de segredos, validações de redirect/input realmente exploráveis, perda ou corrupção de dados.
   - Arquivos fora de escopo, mocks locais, `console.log` sensível ou artefatos compilados prontos para vazar no commit.
3. **Ciclo de Vida, UI e Performance Real (React / React Native / Web):**
   - Mutações diretas de estado, props ou dados em cache (ex.: React Query) que quebram renderização/sincronização, `useEffect` com dependências instáveis causando loops ou execuções indevidas, listeners/timers sem cleanup, `setState` após unmount quando relevante para a versão do React usada no repo.
   - Frontend Web: classes ausentes/quebradas em CSS Modules (falha silenciosa de estilo) e regressões reais de acessibilidade funcional (ex.: controles interativos inacessíveis por teclado/leitor de tela).
   - Se envolver `app/` (Expo/React Native), consulte as skills de Expo instaladas **apenas** para problemas com impacto real (animação travando JS thread, Safe Area quebrada, navegação incorreta, estados de erro/cache ausentes).
4. **Testes (Condicional ao Projeto):**
   - Só aponte falta de testes se o repositório **já possuir** suíte de testes ativa para aquela camada/módulo e o PR alterar lógica crítica ou corrigir bug sujeito a regressão.
5. **Manutenibilidade Prática (Somente Alto Risco):**
   - Regra de negócio crítica duplicada com alto risco de divergência (respeitando a Regra dos 3 para código simples) ou acoplamento/complexidade que torne um fluxo crítico difícil de entender ou corrigir sem introduzir bugs.

---

### Passo 4 — Regras de Filtragem e Agrupamento

Antes de escrever o relatório, aplique este filtro rigoroso:

- **Agrupe por arquivo ou causa raiz:** Se o mesmo arquivo tiver 2 problemas resolvidos na mesma edição, consolide em **um único apontamento** em vez de espalhá-los em seções diferentes.
- **Corte o ruído:** Se um apontamento for puramente "eu escreveria diferente" ou exigir criar mais código do que simplifica, **remova-o**.
- **Orçamento de Opcionais:** No máximo **3 itens** na seção `OPCIONAL`, em 1 a 2 linhas cada, sem snippets longos.

---

### Passo 5 — Formato do Relatório

Omita seções vazias. Comece sempre com um veredito de 1 linha.

```markdown
# 🔍 Code Review

**Resumo:** X bloqueante(s), Y importante(s), Z opcional(is) — [recomendação direta: pronto para merge / corrigir bloqueantes antes do merge].

## 🔴 BLOQUEANTE

_(Impede merge: bugs reais, crashes, segurança/autorização, migração perigosa, corrupção/perda de dados, risco de vazar mock/arquivo fora de escopo no commit)_

- **[Arquivo:Linha](file:///caminho/do/arquivo#L10)** — Título direto
  - **Problema e Impacto:** Explicação concisa do que quebra e o que o usuário sofre.
  - **Correção:** Snippet mínimo e cirúrgico (apenas o trecho necessário).

## 🟠 IMPORTANTE

_(Corrigir antes do merge ou em follow-up imediato: edge cases prováveis, UX/CSS quebrados, contratos frouxos, race conditions menores, memory leaks, duplicação de regra crítica, testes ausentes em projeto que já testa essa camada)_

- **[Arquivo:Linha](file:///caminho/do/arquivo#L25)** — Título direto
  - **Problema e Impacto:** ...
  - **Correção:** ...

## ⚪ OPCIONAL

_(Máximo 3 itens curtos. Ignorar se não houver nada realmente útil.)_

- **[Arquivo:Linha](file:///caminho/do/arquivo#L40)** — Sugestão direta em 1 frase.
```
