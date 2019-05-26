# Tabela de cenários

Número | Cenário
------ | ------
01     | FP
02     | FP+FA01+FP
03     | FP+FA02+FP

# Tabela de decisão

|         |                                                                                   | 01       | 02         | 03           |
|---------|-----------------------------------------------------------------------------------|----------|------------|--------------|
| Decisão |Preencheu todos os dados? <br> Preencheu dados inválidos? <br> Campo obrigatório vazio? |Sim <br> - <br>- |Sim <br> Sim <br> - |  Não <br> Não <br> Sim |
| Ação    |Confirmar cadastro com sucesso? <br>  Corrigir dados inválidos? <br> Preencher campos vazios?                   | Sim <br> - <br>- |Não <br> Sim <br>- <br> | Não <br> Sim <br> Sim|

# Especificação

## TC01

## Ambiente

* Entidade novo precisa ser cadastrado.

### Procedimento

1. Coletar informação de entidade para cadastro
2. Insere informação nos campos de cadastro
3. Selecionar opção "Cadastrar"

### Valores

|      | Entidade   | CNPJ               | Fone 1         | Fone 2    | Rua       | Nº  | Bairro       | Cidade    | Estado | CEP      |
|------|------------|--------------------|----------------|-----------|-----------|-----|--------------|-----------|--------|----------|
| TC01 | Judocas brasil | 01.454.212/0001-97 | (11) 1234-5678 | 9876-5432 | Rua Piauí | 300 | Higienópolis | São Paulo | SP     | 06564091 |

### Resultados

|      | Mensagem do sistema       |   
|------|---------------------------|
| TC01 | Sistema confirma cadastro de entidade |   

## TC02

### Ambiente
* Entidade novo precisa ser cadastrado mas com dados inválidos.

### Procedimento

1. Coletar informação de entidade para cadastro
2. Insere informação nos campos de cadastro
3. Selecionar opção "confirmar cadastro"
4. Esperar o sistema validar os dados nos campos
5. Sistema Solicita correção de dados
6. Corrigir erros
7. Selecionar opção "confirmar cadastro"

### Valores

|      | Entidade   | CNPJ               | Fone 1         | Fone 2    | Rua       | Nº  | Bairro       | Cidade    | Estado | CEP      |
|------|------------|--------------------|----------------|-----------|-----------|-----|--------------|-----------|--------|----------|
| TC01 | Judocas brasil | AIO | (11) 1234-5678 | LPPP | Rua Piauí | UIO | Higienópolis | São Paulo | SP     | PALSLPOI |

### Resultados

|      | Mensagem do sistema       |   
|------|---------------------------|
| TC02 | Sistema informa que dados inválidos foram fornecidos |

## TC03

### Ambiente
* Cadastrar entidade faltando dados para o cadastro completo

### Procedimento

1. Coletar informação de entidade
2. Insere informação
3. Selecionar opção "confirmar cadastro"
4. Esperar o sistema validar ausência de dados nos campos
5. Sistema Solicita dados obrigatórios
6. Preencher dados vazios
7. Selecionar opção "confirmar cadastro"

### Valores

|      | Entidade   | CNPJ               | Fone 1         | Fone 2    | Rua       | Nº  | Bairro       | Cidade    | Estado | CEP      |
|------|------------|--------------------|----------------|-----------|-----------|-----|--------------|-----------|--------|----------|
| TC01 | Judocas brasil |  | (11) 1234-5678 | LPPP | Rua Piauí |  | Higienópolis | São Paulo | SP     |  |

### Resultados

|      | Mensagem do sistema       |   
|------|---------------------------|
| TC03 | Sistema informa que dados obrigatórios não foram fornecidos |



