## Cadastrar Professor

### DESCRIÇÃO

Efetuar o cadastro de professor no sistema.

### ATORES

1. Funcionário da Secretaria

### PRÉ-CONDIÇÕES
--/--

### FLUXO PRINCIPAL

1. Usuário acessa o cadastro de professores
2. Sistema exibe os professores já cadastrados (exibir todos os campos do cadastro)
3. Usuário seleciona a opção "INCLUIR"
4. Sistema exibe a tela de cadastro de professores, com os seguintes campos: NOME, TURNO, CURSO, ANO, DISCIPLINA.
5. O usuário preenche todos os campos e clica em "SALVAR"
6. O sistema valida as informações de acordo com as regras: RN1, RN2
7. Sistema exibe mensagem de sucesso "Professor cadastrado com sucesso"

### FLUXOS ALTERNATIVOS

** Nome de professor duplicado **

1. Sistema valida regra de negocio RN1
2. Sistema exibe mensagem "já existe professor com o mesmo nome"

### ESTRUTURAS DE DADOS

**(PROFESSOR)**

1. Nome
2. Endereço
3. RG
4. CPF
5. Matéria responsável 

### REGRAS DE NEGÓCIO

(R1) Validar o nome da turma
* O sistema deve permitir o cadastro de professor com um nome já existente, se eles tiverem um cadastro diferente
