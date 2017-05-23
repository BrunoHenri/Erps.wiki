# Cadastrar Aluno

### DESCRIÇÃO

Efetuar o cadastro do aluno no sistema

### ATORES

1. Funcionário da Secretaria 

### PRÉ-CONDIÇÕES

1. Ter um responsável 

### FLUXO PRINCIPAL

1. Usuário acessa o cadastro do aluno.
2. Sistema exibe os alunos já cadastrados(exibir todos os campos do cadastro).
3. Usuário seleciona a opção "INCLUIR"
4. Sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME, TURNO, CURSO, ANO, DISCIPLINA.
5. O usuário preenche todos os campos e clica em "SALVAR"
6. O sistema valida as informações de acordo com as regras: RN1
7. Sistema exibe mensagem de sucesso "Aluno cadastrado com sucesso"

### FLUXOS ALTERNATIVOS

** Nome do aluno pode duplicado **
1. Sistema valida regra de negocio RN1
2. Sistema exibe mensagem "já existe aluno com o mesmo nome"

### ESTRUTURAS DE DADOS

**(ALUNO)**

1. Nome
2. Curso
3. Disciplina
4. Ano Letivo
5. Endereço
6. RG
7. CPF
8. Data de Nascimento
9. Dados do Responsável Acadêmico
10. Dados do Responsável Financeiro  

### REGRAS DE NEGÓCIO

**(R1)** Validar o nome do aluno
* O sistema deve permitir o cadastro de alunos com um nome já existente, se eles tiverem uma matricula diferente