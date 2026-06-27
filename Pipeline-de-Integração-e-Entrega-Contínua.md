# Pipeline CI/CD — Knapsack System

## Visão Geral

Este documento descreve o pipeline de **Integração e Entrega Contínua (CI/CD)** implementado via GitHub Actions para o projeto Knapsack System. O workflow é acionado automaticamente a cada `push` ou `pull request` direcionado à branch `main`, garantindo que o código sempre seja validado e empacotado antes de chegar à branch principal.

---

## Gatilhos do Workflow

| Evento | Branch alvo |
|--------|-------------|
| `push` | `main` |
| `pull_request` | `main` |

---

## Ambiente de Execução

O pipeline roda em um agente **Ubuntu (última versão estável)** provisionado pelo GitHub Actions, com Python **3.11** configurado a cada execução.

---

## Etapas do Pipeline

### 1. Checkout do Repositório
O agente clona o código-fonte do repositório, tornando todos os arquivos do projeto disponíveis para as etapas seguintes.

### 2. Configuração do Ambiente Python
O Python 3.11 é instalado e configurado no agente. Em seguida, as dependências do projeto (`mysqlclient` e `eel`) são instaladas via `pip`.

### 3. Execução dos Testes Automatizados
Os testes unitários do projeto são executados com o módulo `unittest` do Python. Esta etapa valida o comportamento esperado do sistema antes de qualquer entrega. **Se algum teste falhar, o pipeline é interrompido aqui e as etapas de entrega não são executadas.**

Atualmente são cobertos dois cenários:
- Caso padrão com múltiplos itens e capacidade definida
- Caso com capacidade zero

### 4. Empacotamento do Projeto (CD)
Após a validação bem-sucedida dos testes, o projeto é compactado em um arquivo `.zip` (`mochila_sistema.zip`). Arquivos desnecessários para distribuição — como a pasta `.git` e ambientes virtuais (`venv`) — são excluídos do pacote.

### 5. Publicação do Artefato (CD)
O arquivo `.zip` gerado é publicado como artefato do GitHub Actions sob o nome `mochila-sistema-artifact`, disponível para download diretamente na interface do repositório por **90 dias** (retenção padrão do GitHub).

---

## Fluxo Resumido

1. Push ou pull request para a branch `main` aciona o pipeline
2. O código do repositório é baixado no agente
3. O ambiente Python 3.11 é configurado e as dependências são instaladas
4. Os testes unitários são executados — em caso de falha, o pipeline é encerrado
5. O projeto é empacotado em um `.zip`
6. O artefato é publicado na aba Actions do repositório

---

## Artefato Gerado

| Campo | Valor |
|-------|-------|
| Nome | `mochila-sistema-artifact` |
| Arquivo | `mochila_sistema.zip` |
| Conteúdo | Código-fonte do projeto (sem `.git` e `venv`) |
| Disponibilidade | Aba **Actions** do repositório → execução correspondente |