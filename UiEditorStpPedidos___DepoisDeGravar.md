# UiEditorStpPedidos — Depois de Gravar

**Localização:** 22736_NKA_ValidacoesGeraisST / Ui / UiEditorStpPedidos.cs

### Objetivo
Sincronizar automaticamente a morada de prestação de serviço (Estabelecimento) entre o Pedido e o Processo relacionado, garantindo que a informação de localização esteja sempre atualizada após a gravação.

### Funcionalidades e Regras
1. **Identificação de Contexto:**
   - O sistema identifica o documento gravado e procura o `ProcessoID` associado através das linhas do pedido.
2. **Hierarquia de Moradas:**
   - **Morada Alternativa:** Se o utilizador selecionou uma morada alternativa no pedido (`CDU_Morada`), o sistema recolhe os detalhes (Rua, CP, Localidade) da tabela de moradas do cliente.
   - **Morada Sede:** Caso não haja morada alternativa selecionada, o sistema assume automaticamente os dados da ficha principal do cliente (Sede).
3. **Atualização Automática (Sincronização):**
   - O campo `CDU_ObjectoEstabelecimento` é atualizado no cabeçalho do **Pedido**.
   - Se o pedido estiver associado a um processo, a mesma informação é replicada para a tabela de **Processos** (`STP_Processos`).

### Notas de Funcionamento
* O processo é transparente para o utilizador e ocorre no milissegundo após a gravação com sucesso.
* Garante que relatórios e documentos posteriores baseados no Processo tenham a morada correta sem intervenção manual.

---
[[Voltar ao Índice|Home]]