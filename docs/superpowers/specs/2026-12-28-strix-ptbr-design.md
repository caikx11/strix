# Strix PT-BR — desenho do fork

## Intenção
Criar `caikx11/strix`, instalável e traduzido para português do Brasil, mantendo a capacidade de atualizar a partir de `usestrix/strix`.

## Objetivos
- Traduzir a interface görünür e a documentação do usuário para pt-BR.
- Preservar APIs, identifiers, configuração e comportamento.
- Manter `upstream` configurado para sincronizar mudanças futuras.

## Não objetivos
- Não traduzir identifiers de código, nomes de classes, comandos ou mensagens internas que não fazem parte da interface do usuário.
- Não forkar o histórico nem reescrever commits upstream.

## Restrições
- Fork real do GitHub, com remoto `origin` próprio e `upstream` original.
- Mudanças limitadas a textos visíveis e documentação.

## Abordagens
1. Fork com texts traduzidos: chosen; preserves upstream merges and delivers the requested Portuguese interface.
2. Apenas README: smaller, but leaves the interface in English.
3. i18n runtime: more invasive and complicates future upstream merges.

## How
Translate user-facing strings and Markdown documentation; keep code identifiers and APIs unchanged. Validate the project checks and upstream remote before publishing.

## Pendente para o builder
Nenhum; escopo e abordagem foram aprovados pelo usuário.
