**Localização:** 22736_NKA_ValidacoesGeraisST / Ui / UiEditorVendas.cs

### Objetivo
Providenciar ferramentas de produtividade que permitam ao utilizador criar registos em módulos técnicos ou atualizar dados financeiros sem sair do fluxo de edição do documento de venda.

---

### 1. Criar Objeto STP (CTRL + E)
**Descrição:** Atalho para registar um novo equipamento/objeto no sistema de Serviços Técnicos com base no artigo da linha selecionada.

* **Condição de Ativação:** O Tipo de Documento deve ter o campo `CDU_PermiteCriacaoOBJ` ativo.
* **Fluxo de Funcionamento:**
    1.  Ao pressionar **CTRL + E**, o sistema valida se existe um cliente e um artigo na linha atual.
    2.  Instancia o formulário customizado `Frm_CriarSTPObjecto`.
    3.  **Transferência de Dados:** O sistema pré-preenche automaticamente o formulário com:
        * Dados da Entidade (Código e Nome).
        * Dados do Artigo (Código, Descrição, Marca e Modelo).
        * Dados do Documento (ID, Série/Número e Data).
        * Dados de Logística (Morada, Localidade e Código Postal de Entrega).
    4.  Apresenta o formulário ao utilizador para conclusão do registo do objeto.

---

### 2. Utilitário de Preços (CTRL + R)
**Descrição:** Atalho para forçar a atualização dos preços unitários das linhas de acordo com a tabela de PVP configurada no cliente.

* **Condição de Ativação:** O Tipo de Documento deve ter o campo `CDU_AtualizaPrecosServTecnicos` ativo.
* **Fluxo de Funcionamento:**
    1.  Ao pressionar **CTRL + R**, é exibida uma confirmação ao utilizador.
    2.  O sistema identifica qual o nível de PVP (1 a 6) definido na ficha do cliente selecionado no documento.
    3.  **Processamento:** O código percorre todas as linhas do documento que possuam um artigo preenchido e executa a função `AtualizaPrecoLinhasEditorVendas`.
    4.  Os preços são atualizados para os valores em vigor na ficha do artigo para aquele perfil de cliente.

---

### Notas de Utilização
* **Contexto de Linha:** O atalho **CTRL + E** depende estritamente da linha que está focada no momento da pressão das teclas.
* **Segurança:** Erros durante a abertura dos formulários ou na leitura de preços são capturados e apresentados em janelas de aviso, impedindo o fecho inesperado do ERP.

---
[[Voltar ao Índice|Home]]