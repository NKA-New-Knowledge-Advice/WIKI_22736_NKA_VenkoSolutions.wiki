**Localização:** 22736_NKA_ValidacoesGeraisST / Ui / UiEditorVendas.cs

### Objetivo
Prevenir erros de faturação e garantir a integridade dos dados, alertando o utilizador caso o mesmo artigo seja inserido em múltiplas linhas do mesmo documento, sempre que esse artigo esteja configurado para tal validação.

### Funcionalidades e Regras
1. **Filtro de Artigos a Validar:**
   - O sistema identifica todos os artigos presentes nas linhas do documento.
   - Verifica, na ficha de cada artigo, se o campo de utilizador `CDU_ValidaDuplicaoVendas` está ativo.
2. **Deteção de Repetições:**
   - O código percorre as linhas e contabiliza as ocorrências dos artigos marcados para validação.
   - Caso um artigo apareça em 2 ou mais linhas, ele é adicionado à lista de duplicados.
3. **Interação com o Utilizador:**
   - Se forem detetados duplicados, é exibida uma caixa de diálogo (`PRI_SimNao`) listando os códigos dos artigos em falta.
   - **Sim:** O utilizador assume a responsabilidade e o ERP prossegue com a gravação.
   - **Não (Defeito):** A gravação é cancelada (`Cancel = true`), permitindo ao utilizador corrigir as linhas.

### Mensagens ao Utilizador
* **Aviso:** "Foram detetados artigos repetidos nas linhas (CÓDIGO_ARTIGO). Pretende continuar a gravação?"
* **Erro Crítico:** Caso ocorra uma falha técnica na consulta à base de dados, a gravação é interrompida por segurança e exibido o erro detalhado.

### Notas Técnicas
* **Otimização (Cache):** O sistema utiliza um dicionário temporário para evitar consultar a ficha do mesmo artigo múltiplas vezes durante a validação do mesmo documento, melhorando a performance em documentos extensos.

---
[[Voltar ao Índice|Home]]