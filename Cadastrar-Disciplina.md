# Cadastrar Disciplina

### DESCRIÇÃO

Efetuar o cadastro das disciplinas dos alunos e dos professores no sistema.

### ATORES

1. Funcionário da Secretaria

### PRÉ-CONDIÇÕES

1. Ter um professor cadastrado como responsável da disciplina.

### FLUXO PRINCIPAL

1. Usuário acessa o cadastro de disciplinas.
2. Sistema exibe as disciplinas já cadastrados (exibir todos os campos do cadastro)
3. Usuário seleciona a opção "INCLUIR"
4. Sistema exibe a tela de cadastro de disciplinas, com os seguintes campos: PROFESSOR RESPONSÁVEL, NOME DISCIPLINA, CARGA HORARIA.
5. O usuário preenche todos os campos e clica em "SALVAR"
6. O sistema valida as informações de acordo com as regras: RN1 e R2.
7. Sistema exibe mensagem de sucesso "Disciplina cadastrado com sucesso"

### FLUXOS ALTERNATIVOS

** Nome da Disciplina **

1. Sistema valida regra de negocio RN1 e R2.

### ESTRUTURAS DE DADOS

**(DISCIPLINA)**

1. PROFESSOR RESPONSÁVEL
2. NOME DISCIPLINA
3. CARGA HORARIA.

### REGRAS DE NEGÓCIO

**(R1)** Validar o nome do responsável

* O sistema não deve permitir o cadastro de disciplinas com um nome já existente mesmo tendo responsáveis diferentes.

**(R2)** Professores

* Professores diferentes podem dar aula da mesma disciplina.