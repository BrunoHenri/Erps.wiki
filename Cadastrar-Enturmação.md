## Cadastrar Enturmação

### DESCRIÇÃO

Efetuar o cadastro de turmas no sistema.

### ATORES

1. Funcionário da Secretaria

### PRÉ-CONDIÇÕES

1. Cadastro de Turma
2. Cadastro de Disciplina

### FLUXO PRINCIPAL

1. Usuário acessa o cadastro de turmas
2. Sistema exibe as turmas já cadastradas (exibir todos os campos do cadastro)
3. Usuário seleciona a opção "INCLUIR"
4. Sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME, TURNO, CURSO, ANO, DISCIPLICA.
5. O usuário preenche todos os campos e clica em "SALVAR"
6. O sistema valida as informações de acordo com as regras: RN1, RN2
7. Sistema exibe mensagem de sucesso "Turma salva com sucesso"

### FLUXOS ALTERNATIVOS

** Nome da turma duplicado **

1. Sistema valida regra de negocio RN1
2. Sistema exibe mensagem "já existe turma com o mesmo nome"

### ESTRUTURAS DE DADOS

****(TURMA)

1. Nome
2. Curso
3. Disciplina
4. Ano Letivo

### REGRAS DE NEGÓCIO

(R1) Validar o nome da turma
* O sistema não deve permitir o cadastro de turma com um nome já existente

(R2) Validar a duplicidade de curso/ano/disciplina
* O sistema deve permitir cadastro de uma única turma por ano para disciplina e curso