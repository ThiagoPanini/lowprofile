# Docs de domínio

Como as skills de engenharia devem consumir a documentação de domínio deste repo ao explorar o código.

## Antes de explorar, leia

- **`GLOSSARY.md`** na raiz do repo, ou
- **`GLOSSARY-MAP.md`** na raiz, se existir: ele aponta para um `GLOSSARY.md` por contexto. Leia cada um que for relevante ao assunto.
- **`docs/adr/`**: leia os ADRs que tocam a área em que você vai trabalhar. Em repos multi-contexto, veja também `src/<contexto>/docs/adr/`.

Se algum desses arquivos não existir, **siga em silêncio**. Não avise da ausência e não sugira criá-los de antemão. A skill `/domain-modeling` (acionada por `/grill-with-docs` e `/improve-codebase-architecture`) os cria sob demanda, quando termos ou decisões são de fato resolvidos.

## Estrutura de arquivos

Este repo é single-context:

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── 0001-exemplo-de-decisao.md
│   └── 0002-outra-decisao.md
└── src/
```

Se um dia virar multi-contexto, aparece um `GLOSSARY-MAP.md` na raiz e cada contexto ganha o próprio `GLOSSARY.md` e `docs/adr/` em `src/<contexto>/`.

## Use o vocabulário do glossário

Quando a saída citar um conceito de domínio (título de issue, proposta de refatoração, hipótese, nome de teste), use o termo como o `GLOSSARY.md` o define. Não escorregue para sinônimos que o glossário evita.

Se o conceito de que você precisa ainda não está no glossário, isso é um sinal: ou você está inventando uma linguagem que o projeto não usa (reconsidere), ou há uma lacuna real (anote para o `/domain-modeling`).

## Sinalize conflitos com ADRs

Se a sua saída contradiz um ADR existente, diga isso de forma explícita em vez de sobrepor em silêncio:

> _Contradiz o ADR-0007 (pedidos com event sourcing), mas vale reabrir porque…_
