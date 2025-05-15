---
title: "Processo de Documentação"
description: "Guia para contribuir com a documentação do projeto"
date: "2025-05-15"
author: "Documentation Team"
status: "active"
---

## Fluxo de Trabalho

1. **Criação**:
   - Use templates para novas features (`/docs/templates`)
   - Adicione arquivos Markdown em `/docs/src`

2. **Validação**:
   ```bash
   python scripts/validate_docs.py
   ```

3. **Geração**:
   ```bash
   python scripts/generate_docs.py
   ```

4. **Publicação**:
   - O CI publica automaticamente na wiki

## Estrutura de Diretórios

```
docs/
  src/                # Fontes Markdown
    features/         # Documentação de features
    architecture/     # Diagramas e decisões
  templates/          # Templates para docs
  dist/               # Docs gerados (automático)
```

## Convenções

- Sempre inclua frontmatter:
  ```yaml
  ---
  title: ""
  description: ""
  ---
  ```

- Use diagramas Mermaid para fluxos

- Referencie issues do GitHub

## Exemplo Completo

Veja [Feature Template](/templates/feature.md.hbs) para referência.
