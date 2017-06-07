# Gerar Mensalidade

###  Nome
Gerar Mensalidade

###  Descrição
Gera boleto da mensalidade.

### Atores
1. Funcionário de Secretaria.
2. Alunos

### Pré-condições
1. [Cadastrar Aluno](Cadastrar-Aluno)

### Fluxo principal
1. Usuário acessa o emissor de boletos.
2. Usuário exibe os boleto pendentes a serem gerados e os que já foram pagos.
3. Usuário seleciona "Gerar Boleto"
4. Sistema exibe a tela o boleto emitido

### Fluxo alternativo

### Estrutura de dados
**(GERAR BOLETO)**
1. Nome do Pagador.
2. Valor a pagar.
3. Método de pagamento.

### Regra de negócio
**(R1)** Gerar Segunda.
* Gera a segunda via de boleto.

**(R2)** Boleto Vencido
* Gera um novo boleto com os juros adicionados ao valor total do mês.