### Nome

Fazer Integração do Sistema com o Banco

### Descrição

Fazer com que os funcionários do departamento financeiro façam a interação entre o sistema com o extrato disponibilizado pelo banco.

### Atores

1. Funcionário do Departamento Financeiro.

### Pré-condições

1. Ter conta em banco.
2. Ter o extrato do banco em mãos.

### Fluxo principal

1. Usuário acessa a tela do relacionado ao financeiro do sistema.
2. Sistema mostra todo o histórico e os saldos disponíveis no sistema (que já foram conciliados).
3. Usuário com acesso ao extrato financeiro faz as alterações no sistema necessárias para fazer com que o histórico no sistema fique igual ao do extrato no banco verificando se o caixa está fechando.
4. Sistema vai exibir o saldo atual e mostrar-rá possíveis erros de conciliação em relação ao saldo no sistema(se houver).
5. O sistema salva os dados inseridos do extrato.

### FLUXOS ALTERNATIVOS

**Fluxo alternativo

Saldo diferente do extrato.
Possíveis erros de saldo.
Erros de permissão, visualização ou permissões de acesso e edição.

### ESTRUTURAS DE DADOS

**(ENTURMAÇÃO)**
1. Data
2. Histórico
3. Débito
4. Crédito
5. Saldo
6. Transferência
7. Depósito

### REGRAS DE NEGÓCIO

**(RN1)**Verificação de lançamentos no sistema duplicados.
* Sistema deve comparar e verificar se o mesmo lançamento foi feito duas vezes.

**(RN2)** Verificar Transferências feitas acima do saldo permitido
* Sistema não deve permitir transferências superiores ao saldo.

**(RN3)** Verificar Depósitos feitas acima do saldo permitido
* Sistema não deve permitir depósitos superiores ao saldo.