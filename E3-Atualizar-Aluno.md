# Tabela de cenários

Número | Cenário
------ | ------
01     | FP
02     | FP+FA01
03     | FP+FA02+FP
04     | FP+FA03+FP

# Tabela de decisão

|         |                                                                                                                            | 01                      | 02                      | 03                                  | 04                          |
|---------|----------------------------------------------------------------------------------------------------------------------------|-------------------------|-------------------------|-------------------------------------|-----------------------------|
| Decisão | Secretário sabe o número de registro de aluno?<br>  Dados válidos foram incluídos? <br> Os dados devem ser incluídos? <br> | Sim <br>  - <br> - <br> | Não <br>  - <br> - <br> | Sim <br> Sim <br> - <br>   | Sim <br>  Não <br> Sim <br> |
| Ação    | Seleciona opção buscar buscar? <br> Corrige dados? <br> Fornece mais dados?                                                | Não <br> - <br> - <br>  | Sim <br> - <br> - <br>  | Não <br> Sim <br> - <br>            | Não <br> Não <br> Sim <br>  | 

# Especificação

## TC01

### Ambiente

* Aluno já estar cadastrado
* Nome do aluno ser "Jhonny" e o número de registro ser "124", CPF 432.677.576-98, email ser jhonny@r.com, data-nascimento 07/10/97, RG 48.165.227-4, orgão SSP, telefone 1 ser 1234-5678 

### Procedimento
1. Selecionar opção "atualizar aluno"
2. Fornecer número CBJ do aluno
3. Fornecer novos dados
4. Selecionar a opção "atualizar dados"

### Valores

|      | Nome  | CBJ | CPF            | E-mail          | Data-Nascimento | RG           | Órgão | Fone 1        | Fone 2     |
|------|-------|-----|----------------|-----------------|-----------------|--------------|-------|---------------|------------|
| TC01 | Jhonny | 124 | 432.677.576-98 | jhonny@r.com | 07/10/97        | 48.165.227-4 | SSP   | (11)1234-5678 | 96460-1611 |

### Resultados

|      | Nome do Aluno | Mensagem do sistema           |
|------|---------------|-------------------------------|
| TC01 | João          | Confirma atualização de dados |

## TC02

### Ambiente

* Aluno já estar cadastrado
* Nome do aluno ser "João" e o número de registro ser "124"
* O secretário não sabe o número de registro do aluno

### Procedimento

1. Selecionar opção "procurar aluno"
2. Fornece dados
3. Seleciona "buscar"
4. Seleciona aluno buscado

### Valores

|      | Nome          | CBJ                           |
|------|---------------|-------------------------------|
| TC01 | Joãoo         | 124                           |

### Resultados

|      | Ação do sistema | 
|------|-----------------|
| TC01 | Retorna lista de possíveis alunos|

## TC03

### Ambiente

* Aluno já estar cadastrado
* Número de registro do aluno ser 124

### Procedimento

1. Selecionar opção "atualizar aluno"
2. Fornece número de registro de aluno
3. Fornece novos dados do aluno
4. Seleciona a opção "atualizar dados"
5. Fornece número de registro do aluno
6. Fornece novos dados corrigidos do aluno
7. Seleciona a opção "atualizar dados"

### Valores

|      | Nome do Aluno | CBJ | CBJ Digitado | Nome-Novo |
|------|---------------|-----|--------------|-----------|
| TC01 | Joãoo         | 124 | 125          | Jo        |
| TC02 | Joãoo         | 124 | 125          | Jo        |

### Resultados

|      | Nome do Aluno | Mensagem do sistema                  |
|------|---------------|--------------------------------------|
| TC01 | Jo            | Confirma atualização dos dados       |
| TC02 | Joãoo         | Informa que dados inválidos foram fornecidos |

## TC04

### Ambiente

* Aluno já estar cadastrado
* Número de registro do aluno ser 124

### Procedimento

1. Selecionar opção "atualizar aluno"
2. Fornece número de registro de aluno
3. Fornece novos dados do aluno
4. Seleciona a opção "atualizar dados"
5. Fornece número de registro do aluno
6. Fornece dados que faltaram
7. Seleciona a opção "atualizar dados"

### Valores

|      | Nome do Aluno | CBJ | CBJ Digitado | Nome-Novo |
|------|---------------|-----|--------------|-----------|
| TC01 | Joãoo         | 124 |              | Jo        |
| TC02 | Joãoo         | 124 |              | Jo        |

### Resultados

|      | Nome do Aluno | Mensagem do sistema                  |
|------|---------------|--------------------------------------|
| TC01 | Jo            | Confirma atualização dos dados       |
| TC02 | Joãoo         | Informa que dados obrigatórios não foram fornecidos |