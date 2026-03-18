**Localização:** 22736_NKA_ValidacoesGeraisST / Ui / UiFichaStpObjectos.cs

### Objetivo
Garantir que os dados de localização e instalação do Objeto (Equipamento) sejam automaticamente preenchidos e padronizados com base na Morada Alternativa do Cliente, evitando a introdução manual de dados já existentes.

### Funcionalidades e Regras
1.  **Recuperação de Contexto:**
    * O sistema utiliza a classe utilitária `ClsNkaUtils` para obter o Cliente e o Código da Morada Alternativa associados ao objeto acabado de gravar.
2.  **Consulta de Localização:**
    * Caso exista uma **Morada Alternativa** definida, o sistema consulta a tabela `MoradasAlternativasClientes`.
    * Recolhe os campos: Morada, Morada2, CP, Localidade e CpLocalidade.
3.  **Processamento e Formatação:**
    * **Concatenação:** Une a "Morada" e "Morada2" usando um separador `|`, removendo espaços vazios.
    * **Tratamento de Dados:** Limpa caracteres residuais e prepara a string para evitar erros de sintaxe SQL (tratamento de aspas).
4.  **Sincronização Automática (Update):**
    * O sistema executa uma atualização direta na tabela `STP_Objectos` para o registo atual, preenchendo:
        * **MoradaInst**: Morada formatada.
        * **LocalInst**: Localidade.
        * **codPostalInst**: Código Postal.
        * **CodPostalLocal**: Localidade do código postal.
        * **CDU_ObjectoEstabelecimento**: Uma string combinada contendo o `Código da Morada | Morada Completa`.

### Notas de Funcionamento
* **Automatização:** Este evento elimina a necessidade de o utilizador preencher manualmente os dados de instalação sempre que o equipamento está sediado num estabelecimento já conhecido do cliente.
* **Integridade:** Ao usar o `DepoisDeGravar`, o sistema garante que a sincronização ocorre apenas após a confirmação de que os dados base do objeto foram salvos com sucesso.

---
[[Voltar ao Índice|Home]]