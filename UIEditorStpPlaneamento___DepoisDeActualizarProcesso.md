**Localização:** 22736_NKA_ValidacoesGeraisST / Ui / UIEditorStpPlaneamento.cs

### Objetivo
Garantir a transição automática do estado do processo assim que este é integrado ou modificado no módulo de Planeamento, assegurando que o fluxo de trabalho (*workflow*) segue para a fase seguinte sem intervenção manual.

### Funcionalidades e Regras
1. **Alteração Automática de Estado:**
   - Assim que o planeamento do processo é atualizado, o sistema acede ao objeto do Processo (`StpBEProcesso`) através do seu ID único.
   - O estado do processo é forçado para o código **"PPL"** (Planeamento).
2. **Persistência de Dados:**
   - O sistema utiliza os serviços técnicos do ERP (`BSO.ServicosTecnicos.Processos`) para validar e gravar a alteração de estado diretamente na base de dados.

### Notas de Funcionamento
* **Automatização:** Esta regra evita que o utilizador tenha de abrir a ficha do processo manualmente para alterar o estado após planear as tarefas.
* **Integridade:** Se ocorrer algum erro durante a atualização (por exemplo, processo bloqueado por outro utilizador), o sistema interrompe a operação e apresenta um alerta técnico.

---
[[Voltar ao Índice|Home]]