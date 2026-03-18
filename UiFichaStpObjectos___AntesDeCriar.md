**Localização:** 22736_NKA_ValidacoesGeraisST / Ui / UiFichaStpObjectos.cs

### Objetivo
Automatizar a criação de novos objetos no sistema, garantindo que cada novo equipamento recebe um código sequencial único e uma estrutura de descrição predefinida, minimizando o erro humano e a necessidade de introdução manual de códigos.

### Funcionalidades e Regras
1. **Numeração Automática (Cálculo do Próximo ID):**
   - Assim que o utilizador clica em "Novo", o sistema invoca a função utilitária `ClsVarios.DaProximoObjectoVenko`.
   - Esta função consulta a base de dados (BSO/PSO) para determinar qual o próximo número de série ou código de objeto disponível de acordo com as regras de negócio da Venko.
   - O campo `Objecto.Objecto` (Código) é preenchido automaticamente com este valor.
2. **Inicialização de Descrição:**
   - O campo `Objecto.Descricao` é preenchido com o texto temporário `"<Descrição do Objecto>"`.
   - Serve como um lembrete visual para o utilizador de que deve definir o nome/modelo do equipamento.

### Notas de Funcionamento
* **Prevenção de Erros:** Ao gerar o código antes da edição, o sistema garante que não existem conflitos de chaves duplicadas.
* **Feedback Técnico:** Caso ocorra uma falha na geração do próximo número (ex: perda de ligação ao servidor), o sistema apresenta uma mensagem de erro detalhada indicando o local da falha (`UiFichaStpObjectos : AntesDeCriar`).

---
[[Voltar ao Índice|Home]]