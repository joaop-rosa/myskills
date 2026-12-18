---
name: task-breakdown
description: >-
  Cria e organiza tasks de desenvolvimento (título, referência visual, descrição, escopo técnico e critérios de aceite) prontas para cadastro em boards, com escrita humana, direta e sem acoplamento a arquivos de código. Ative quando o usuário pedir para 'criar tasks', 'quebrar em tasks', 'identificar tasks', 'gerar backlog' ou estruturar demandas a partir de layouts, requisitos ou código.
---

# Task Breakdown

Padrão objetivo para estruturar e redigir tasks de desenvolvimento prontas para copiar e colar em qualquer board (Jira, GitLab, ClickUp, Azure DevOps, etc.).

## Regras

1. **Escrita humana:** sempre ler e aplicar a skill `humanizer` para a redação e revisão do texto das tasks.
2. **Linguagem funcional, sem arquivos de código:** nunca citar nomes de arquivos, extensões ou caminhos de diretório. Escrever sempre em termos de funcionalidade, tela, módulo ou integração.
3. **Tasks autocontidas:** nunca referenciar números de outras tasks dentro do texto (ex.: "Task 2", "criado na Task 5"), pois os IDs mudam no board. Citar sempre o nome da seção, tela ou funcionalidade.
4. **Sem tasks isoladas de componentes compartilhados:** criar ou evoluir componentes reutilizáveis dentro da primeira task que os utiliza, indicando no texto onde mais eles serão (ou já são) usados.
5. **Não descrever visual óbvio:** em tasks de interface, não detalhar cores, espaçamentos, colunas ou textos que já estão no layout. Usar o campo `Layout / Referência visual` para anexar prints ou link do Figma e focar o texto apenas em regras de negócio, interações, estados vazios, URLs e restrições técnicas.
6. **Sem redundância entre seções:** não repetir o título na descrição e não duplicar os mesmos itens entre `Escopo técnico` e `Critérios de aceite`.
7. **Escopo enxuto e realista:**
   - Não assumir alterações em APIs ou integrações externas sem confirmar antes; se houver lacuna de dados, sinalizar ao usuário.
   - Em refatorações ou relayouts grandes, começar com uma task de setup/esqueleto (limpando o legado exclusivo e preparando a base das telas) para que as demais tasks foquem direto na implementação.
   - Não criar frentes genéricas de "QA e limpeza final" sem pedido.
   - Se a entrega exigir cadastros ou configurações manuais após o deploy (painel, CMS, feature flags, páginas), incluir uma task final para configuração nos ambientes (homologação e produção).

## Como conduzir

1. Ler os insumos (requisitos, prints, Figma) e investigar o repositório em segundo plano para identificar o que já existe, componentes compartilhados e restrições técnicas.
2. Se houver dúvidas que mudam o escopo, listar perguntas curtas e diretas antes de fechar a versão final.
3. Organizar as tasks por frente de trabalho na ordem natural de execução e entregar no chat ou em um arquivo `.md` na raiz do projeto, conforme pedido.

## Template por task

```markdown
### Task N: [<Camada>] <título curto e direto>

**Layout / Referência visual:** *(apenas em tasks de interface)*
- `[Anexar prints desktop/mobile da seção e link do Figma]`

**Descrição:**
<1 a 2 frases diretas com o objetivo da task.>

**Escopo técnico:**
- <Regra, comportamento, interação, URL ou restrição técnica.>
- <Nota de reuso ou isolamento de componente compartilhado, indicando onde mais ele aparece.>

**Critérios de aceite:**
- <Condição objetiva e verificável de pronto.>
```
