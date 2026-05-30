## Tabela Resumo dos Bugs

| ID | Título/Descrição do Bug | Severidade | Módulo |
| :--- | :--- | :--- | :--- |
| **BUG-001** | Saldo exibe `NaN` ao depositar valor não numérico (letras/símbolos) | Alta | Depósito |
| **BUG-002** | Depósito de valor negativo diminui o saldo do cliente | Crítica | Depósito |
| **BUG-003** | Saque de valor não numérico (letras/símbolos) corrompe o saldo para `NaN` | Alta | Saque |
| **BUG-004** | Saque de valor negativo aumenta o saldo do cliente (fraude de saldo) | Crítica | Saque |
| **BUG-005** | Transferência Pix sem validação de fundos (permite saldo negativo) | Crítica | Pix |
| **BUG-006** | Transferência Pix de valor negativo adiciona saldo ao remetente | Crítica | Pix |
| **BUG-007** | Erros de ortografia ("realizádo com suceso") na mensagem de sucesso | Baixa | Interface / Notificação |
| **BUG-008** | Saque de valor zero (R$ 0,00) é permitido e registrado no histórico | Média | Saque |
| **BUG-009** | Logout não limpa o estado da conta (saldo e histórico mantidos após deslogar) | Crítica | Login / Segurança |
| **BUG-010** | Chave Pix muito longa causa estouro de layout na tabela de transações | Média | Histórico / Interface |
| **BUG-011** | Gráfico de movimentação é estático e não se altera com as transações | Baixa | Dashboard |
| **BUG-012** | Entrada com separador de milhar brasileiro (ex: 1.000,00) resulta em `NaN` | Alta | Validação |

---
