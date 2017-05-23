# Cadastrar Responsável

### DESCRIÇÃO

Efetuar o cadastro do responsável do aluno no sistema.

### ATORES

1. Funcionário da Secretaria

### PRÉ-CONDIÇÕES

1. Ser maior de 18 anos.

### FLUXO PRINCIPAL

1. Usuário acessa o cadastro de responsáveis.
2. Sistema exibe os responsáveis já cadastrados (exibir todos os campos do cadastro)
3. Usuário seleciona a opção "INCLUIR"
4. Sistema exibe a tela de cadastro de responsáveis, com os seguintes campos: NOME, CPF, RG, IDADE, ALUNO Á SER RESPONSÁVEL.
5. O usuário preenche todos os campos e clica em "SALVAR"
6. O sistema valida as informações de acordo com as regras: RN1.
7. Sistema exibe mensagem de sucesso "Responsável cadastrado com sucesso"

### FLUXOS ALTERNATIVOS

**Nome de responsável duplicado**

1. Sistema valida regra de negocio RN1

### ESTRUTURAS DE DADOS

**(RESPONSÁVEL)**

1. NOME
2. CPF
3. RG
4. IDADE
5. ENDEREÇO
6. ALUNO Á SER RESPONSÁVEL.

### REGRAS DE NEGÓCIO

**(R1)** Validar o nome do responsável

* O sistema deve permitir o cadastro de responsáveis com um nome já existente, pois eles podem ser responsáveis por mais de um aluno.