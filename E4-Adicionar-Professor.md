# Tabela de cenários

Número | Cenário
------ | ------
01     | FP
02     | FP+FA01+FP
03     | FP+FA02+FP
04     | FP+FA03+FP

# Tabela de decisão

|         |                                                                                                                            | 01                      | 02                      | 03                                  | 04                          |
|---------|----------------------------------------------------------------------------------------------------------------------------|-------------------------|-------------------------|-------------------------------------|-----------------------------|
| Decisão | Sistema encontra professor?<br>  Dados inválidos foram fornecidos? <br> Dados obrigatórios faltaram ser fornecidos? <br> | Sim <br>  - <br> - <br> | Não <br>  - <br> - <br> | Sim <br> Sim <br> - <br>   | Sim <br>  Não <br> Sim <br> |
| Ação    | Buscar filiado?? <br> Corrige dados? <br> Fornece dados obrigatórios que faltaram?                                                | Não <br> - <br> - <br>  | Sim <br> - <br> - <br>  | Sim <br> Sim <br> - <br>            | Sim <br> Não <br> Sim <br>  | 

# Especificação

## TC01

### Ambiente

* Professor não possui cadastro

### Procedimento

1. Selecionar opção "cadastrar professor"
2. Insere dados do professor
3. Selecionar a opção "confirmar cadastro"

|      | Nome  | CBJ | CPF            | E-mail          | Data-Nascimento | RG           | Órgão | Fone 1        | Fone 2     |
|------|-------|-----|----------------|-----------------|-----------------|--------------|-------|---------------|------------|
| TC01 | Jamil | 3171 | 301.886.577-69 | jamil@knj.com | 14/10/50       | 43.167.887-9 | SSP   | (11)1234-5678 | 96860-1612 |

### Resultados

|      |  Mensagem do sistema           |
|------| -------------------------------|
| TC01 | Confirma cadastro do professor |

## TC02

### Ambiente

* Professor possui cadastro como aluno
* Nome do professor ser "Jamil" e o número de registro ser "3171"

### Procedimento 
1. Seleciona opção "Cadastrar professor"
2. Seleciona opção "Buscar Filiado"
3. Seleciona "buscar"
4. Seleciona "buscar"

### Valores

|      | Nome          | CBJ                           |
|------|---------------|-------------------------------|
| TC01 |Jamil          | 3171                          |

### Resultados

|      | Mensagem do sistema | 
|------|-----------------|
| TC01 | Informa que não encontrou nenhum resultado para aquela pesquisa|

## TC03

### Ambiente

* Professor não ser cadastrado
* Ter entidade já cadastrada

### Procedimento

1. Selecionar opção "cadastrar professor"
2. Insere dados do professor
3. Insere entidade
4. Seleciona "confirmar cadastro"
5. Insere dados corrigidos do professor
6. Insere entidade
7. Seleciona "confirmar cadastro"

### Valores

|      | Nome          | CBJ                           |
|------|---------------|-------------------------------|
| TC01 |Jamil          | 3172                          |

### Resultados

|      | Mensagem do sistema | 
|------|-----------------|
| TC01 |Informa que dados inválidos foram fornecidos|

## TC04

### Ambiente

* Professor não ser cadastrado
* Ter entidade já cadastrada

### Procedimento

1. Selecionar opção "cadastra professor"
2. Insere dados do professor
3. Insere entidade
4. Seleciona a opção "confirma cadastro"
5. Insere dados obrigatórios
6. Insere entidade
7. Seleciona "confirmar cadastro"

### Valores

|      | Nome          | CBJ                           |
|------|---------------|-------------------------------|
| TC01 |Jo             |                     |

### Resultados

|      | Mensagem do sistema | 
|------|-----------------|
| TC01 |Informa que dados obrigatórios não foram fornecidos|




