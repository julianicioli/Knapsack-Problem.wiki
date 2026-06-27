# 📋 Relatório de Testes Manuais — Knapsack System

Este documento apresenta a especificação e os resultados dos testes manuais realizados no **Knapsack System**, validando o fluxo principal desde a autenticação até o algoritmo de otimização da mochila para o transporte de cargas.

---

## ℹ️ Informações Gerais
* **Responsável pela Execução: Brígida Adrianne de Oliveira Pimentel
* **Data dos Testes:** 21/06/2026
* **Versão do Sistema:** v1.0
* **Tipo de Teste:** Funcional / Interface (UI) 

---

## 🛠️ Casos de Teste Executados

### CT-001: Validar Login da Transportadora
| Campo | Descrição |
| :--- | :--- |
| **Código do Teste** | CT-001 |
| **Nome do Teste** | Validar Login com Usuário Cadastrado  |
| **Módulo/Tela** | Tela de Login  |
| **Prioridade** | Alta |
| **Objetivo do Teste** | Validar se o sistema autentica corretamente usuários cadastrados  |
| **Explicação da Tela** | Tela de acesso inicial para segurança e segmentação dos dados da transportadora. |
| **Pré-condições** | Usuário/Transportadora previamente cadastrado no banco de dados. |
| **Dados de Entrada** | Email: `pimenteltransporte@gmail.com` / Senha: `********`  |
| **Passos para Execução** | 1. Abrir a tela de login;<br>2. Inserir o e-mail cadastrado;<br>3. Inserir a senha correspondente;<br>4. Clicar no botão "Entrar". |
| **Resultado Esperado** | Exibição de alerta de sucesso e redirecionamento para a tela principal do sistema. |
| **Resultado Obtido** | Alerta "Login realizado com sucesso!" exibido e acesso liberado. |
| **Status** | ✅ **APROVADO**  |
| **Evidências**
<img width="709" height="538" alt="Login" src="https://github.com/user-attachments/assets/420dbb6c-aa52-4e42-8015-201470ee864a" />
so.png`  

---

### CT-002: Cadastro de Nova Transportadora
| Campo | Descrição |
| :--- | :--- |
| **Código do Teste** | CT-002 |
| **Nome do Teste** | Validar Cadastro de Transportadora |
| **Módulo/Tela** | Tela de Cadastro |
| **Prioridade** | Alta |
| **Objetivo do Teste** |Verificar o correto armazenamento e validação de uma nova transportadora parceira. |
| **Explicação da Tela** | Formulário de coleta de dados empresariais e geográficos para registro no sistema. |
| **Pré-condições** | O CNPJ e o e-mail informados não devem estar previamente registrados. |
| **Dados de Entrada** | Razão Social: `PIMENTEL TRANSPORTES`<br>Nome Fantasia: `PIMENTEL`<br>CNPJ: `15121144000100`<br>Telefone: `3534431905`<br>E-mail: `pimenteltransporte@gmail.com`<br>Endereço: `Rua das Flores, 10 - Centro`<br>Cidade: `Jacutinga`<br>Estado: `Minas Gerais`  |
| **Passos para Execução** | 1. Acessar a tela de cadastro através do link "Cadastre-se";<br>2. Preencher todos os campos obrigatórios;<br>3. Marcar a checkbox de confirmação de dados;<br>4. Clicar em "Criar conta". |
| **Resultado Esperado** | Disparo do evento via Eel, inserção bem-sucedida no banco de dados e alerta visual de sucesso. |
| **Resultado Obtido** | Pop-up do navegador exibindo "Transportadora cadastrada com sucesso!". |
| **Status** | ✅ **APROVADO** |
| **Evidências**
<img width="709" height="800" alt="Cadastro transportadora" src="https://github.com/user-attachments/assets/51f6ee30-596a-4ae0-a71f-8c3fe6fae5ee" />

| **Observações** | Os campos de máscara (CNPJ e Telefone) processaram os dados sem quebras no banco. |

---

### CT-003: Cadastro do Transporte (Veículo e Motorista)
| Campo | Descrição |
| :--- | :--- |
| **Código do Teste** | CT-003 |
| **Nome do Teste** | Validar Vínculo de Veículo e Motorista |
| **Módulo/Tela** | Cadastro de Transporte (Etapa 1) |
| **Prioridade** | Média  |
| **Objetivo do Teste** | Validar os limites físicos de dimensões e peso máximo que o veículo suporta antes da carga. |
| **Explicação da Tela** | Formulário de parametrização do modal logístico utilizado na viagem. |
| **Pré-condições** | Transportadora estar devidamente logada na sessão. |
| **Dados de Entrada** | Motorista: `João Almeida`<br>Placa: `XBB-1514`<br>Tipo: `Caminhão`<br>Carga: `Não perecível`<br>Dimensão: `30 m³`<br>Capacidade Máxima: `3000 kg`<br>Destino: `São Paulo, SP`<br>Horários: Saída `07:00` / Chegada `14:00`  |
| **Passos para Execução** | 1. Preencher os dados do condutor e especificações do caminhão;<br>2. Definir destino e janelas de horário;<br>3. Clicar no botão "Próximo". |
| **Resultado Esperado** | Persistência temporária ou definitiva dos dados do transporte e avanço para a etapa de estoque/itens. |
| **Resultado Obtido** | Mensagem de "Cadastro de Transporte realizado com sucesso!" gerada e fluxo continuado. |
| **Status** | ✅ **APROVADO**  |
| **Evidências** 
<img width="709" height="756" alt="Cadastro transporte" src="https://github.com/user-attachments/assets/b068dff7-d2d6-456c-9790-c4b6cc520c4d" />



---

### CT-004: Cadastro de Itens e Otimização da Mochila (Knapsack)
| Campo | Descrição |
| :--- | :--- |
| **Código do Teste** | CT-004  |
| **Nome do Teste** | Processamento Matemático do Algoritmo da Mochila  |
| **Módulo/Tela** | Cadastro de Itens / Estoque (Etapa 2) |
| **Prioridade** |Crític |
| **Objetivo do Teste** |Garantir que a lógica em Python resolva corretamente o problema da mochila booleana/fracionária respeitando o limite máximo de peso do caminhão (3000 kg). |
| **Explicação da Tela** | Interface de adição de itens com pesos e valores individuais, exibindo o resultado otimizado no rodapé. |
| **Pré-condições** | CT-003 concluído para herança do limite de peso (3000 kg). |
| **Dados de Entrada** | Inserção de 7 itens totalizando originalmente 6100 kg e R$ 8700,00. |
| **Passos para Execução** | 1. Adicionar a lista de itens com seus respectivos pesos e valores usando o botão dinâmico "Adicionar item";<br>2. Clicar em "Calcular Otimização". |
| **Resultado Esperado** |O sistema deve filtrar matematicamente os melhores itens cuja soma de peso não ultrapasse 3000 kg, maximizando o valor financeiro e salvando o estado. |
| **Resultado Obtido** | **Sucesso.** O algoritmo selecionou: Palete de Sucos (800kg), Carga Caixa de Óleo (1000kg), Fardo de Papelão (900kg) e Fardo Resma Sulfite (300kg).<br>Soma do peso: exatamente **3000 kg**.<br>Valor Otimizado: **R$ 4800,00**.<br>Log: `Banco de Dados: Salvo e Otimizado`. |
| **Status** | ✅ **APROVADO**  |
| **Evidências**
<img width="604" height="1167" alt="Cálculo Otimização" src="https://github.com/user-attachments/assets/6e5810db-4b8a-417f-bafb-e30da80cd124" />

| **Observações** |O algoritmo se provou estável, realizando a combinação exata para atingir o limite exato de 3000 kg configurado no veículo do teste CT-003. |