Welcome to the church-api wiki!
# Regras para Criação de Branches e Pull Requests

## Criação de Branches

- As branches devem ser criadas a partir da branch `main`. Isso garante que você está começando a partir da versão mais atual do código.

## Pull Requests

- Após realizar suas alterações na branch, você deve abrir um Pull Request (PR) direcionado à branch `develop`. Isso permite que as alterações sejam revisadas e testadas antes de serem mescladas na branch `main`.

## Fluxo de Trabalho

1. **Criar uma nova branch** a partir da `main` usando a convenção de nomenclatura:

# Convenção de Nomenclatura de Branches

## Padrão de Nomeação

A nomenclatura das branches deve seguir o padrão: 
- tipo/numero-da-issue
### Componentes:

- **tipo**: Representa a natureza da alteração. Exemplos comuns incluem:
  - `feature`: para novas funcionalidades
  - `bugfix`: para correções de bugs
  - `hotfix`: para correções urgentes
  - `chore`: para tarefas de manutenção
  - `refactor`: para refatorações de código

- **numero-da-issue**: O número da issue relacionada a essa alteração, facilitando o rastreamento.

# Convenção de Commits

## Padrão de Nomeação

Os commits devem seguir o padrão:

### Componentes

- **tipo**: Indica a natureza da alteração. Exemplos comuns incluem:

- **escopo**: O número da issue relacionada a essa alteração, facilitando o rastreamento.

- **mensagem**: Uma descrição clara e concisa da alteração.

## Exemplo
feat(1): criando rota para listar usuario

## Observações

Manter consistência na nomenclatura é fundamental para facilitar a colaboração e a identificação rápida das branches. Para mais informações sobre boas práticas, você pode consultar a [documentação oficial do Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).