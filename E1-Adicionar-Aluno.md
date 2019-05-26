# Tabela de cenários

Número | Cenário
------ | ------
01     | FP
02     | FP+FA01+FP
03     | FP+FA02+FP

# Tabela de decisão

|         |                                                                                   | 01       | 02         | 03           |
|---------|-----------------------------------------------------------------------------------|----------|------------|--------------|
| Decisão | Preecheu todos os dados? <br> Preencheu com dados inválidos <br> Identificou o campo até? | Sim <br>- <br>- | Sim <br> Sim <br> - | Não <br> Não <br> Sim |
| Ação    | Confirmar cadastro? <br> Corrigir dados? <br>  Preencher campos vazios?                    | Sim <br>- <br>- | Não  <br>Sim <br>- <br> | Não <br> Sim <br> Sim |

# Especificação

## TC01

### Ambiente

* Um ambiente não é necessário nesse caso

### Procedimento
1. Um ambiente não é necessário nesse caso
2. Pegar informação de aluno
3. Insere informação
4. Selecionar opção "confirmar cadastro"

### Valores

|      | Nome  | CBJ | CPF            | E-mail          | Data-Nascimento | RG           | Órgão | Fone 1        | Fone 2     |
|------|-------|-----|----------------|-----------------|-----------------|--------------|-------|---------------|------------|
| TC01 | Paulo | 123 | 467.930.478-25 | phg.@h.com | 01/11/99        | 43.786.987-2 | SSP   | (11)1111-1111 | 96460-1611 |

### Resultados

|      | Mensagem do sistema       |   
|------|---------------------------|
| TC01 | Sistema confirma filiação |   

## TC02

### Ambiente
Não possui ambiente

### Procedimento

1. Um ambiente não é necessário nesse caso
2. Pegar informação de aluno
3. Insere informação
4. Selecionar opção "confirmar cadastro"
5. Corrige erros
6. Selecionar opção "confirmar cadastro"

### Valores

|      | Nome  | CBJ | CPF            | E-mail          | Data-Nascimento | RG           | Órgão | Fone 1        | Fone 2     |
|------|-------|-----|----------------|-----------------|-----------------|--------------|-------|---------------|------------|
| TC01 | Paulo | 123 | XXXXXXXXXXXXXX | phg.@h.com | 01/11/99        | XXXXXXXXXXXXXX | SSP   | (11)1111-1111 | 96460-1611 |

### Resultados

|      | Mensagem do sistema       |   
|------|---------------------------|
| TC01 | Sistema informa que dados inválidos foram fornecidos |  

## TC03

### Ambiente
Não possui ambiente

### Procedimento
1. Um ambiente não é necessário nesse caso
2. Pegar informação de aluno
3. Insere informação
4. Selecionar opção "confirmar cadastro"
5. Solicita dados obrigatórios
6. Selecionar opção "confirmar cadastro"

### Valores

|      | Nome  | CBJ | CPF            | E-mail          | Data-Nascimento | RG           | Órgão | Fone 1        | Fone 2     |
|------|-------|-----|----------------|-----------------|-----------------|--------------|-------|---------------|------------|
| TC01 | Paulo | 123 |                | phg.@h.com | 01/11/99        | 43.786.987-2 | SSP   | (11)1111-1111 | 96460-1611 |

### Resultados

|      | Mensagem do sistema       |   
|------|---------------------------|
| TC01 | Sistema informa que dados obrigatórios não foram fornecidos | 



