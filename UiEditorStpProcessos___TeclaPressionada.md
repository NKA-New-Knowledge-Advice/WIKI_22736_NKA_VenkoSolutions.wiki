**Localização:** 22736_NKA_ValidacoesGeraisST / Ui / UiEditorStpProcessos.cs

### Objetivo
Disponibilizar um atalho de teclado rápido para permitir a alteração assistida do Objeto associado a um Processo, utilizando um formulário customizado para seleção do destino.

### Funcionalidades e Regras
1. **Atalho de Ativação:**
   - O evento é disparado ao pressionar a combinação de teclas **CTRL + Q** (KeyCode 'Q' + Shift 2).
2. **Interface Customizada (Frm_AlteraObjecto):**
   - Ao ativar o atalho, o sistema instancia um formulário externo (`Frm_AlteraObjecto`) e transmite automaticamente o contexto atual do processo:
     - ID do Processo e ID do Cliente.
     - Código e Descrição do Objeto de Origem.
     - Dados do Estabelecimento.
3. **Atualização do Processo:**
   - Se o utilizador selecionar um novo objeto no formulário e confirmar (OK), o sistema recebe o `IdObjecto_Destino`.
   - O campo `ObjectoID` do processo em edição é atualizado automaticamente com o novo valor selecionado.

### Notas de Funcionamento
* **Feedback de Erro:** Caso o formulário não seja carregado corretamente ou a operação seja cancelada com erro, o sistema apresenta uma mensagem crítica com o código do erro.
* **Segurança:** A alteração apenas é refletida no objeto de negócio do processo; o utilizador deverá gravar o processo no editor para persistir a alteração na base de dados.

---
[[Voltar ao Índice|Home]]