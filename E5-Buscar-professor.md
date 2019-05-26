# Tabela de cenários

Número | Cenário
------ | ------
01     | FP
02     | FP+FA01+FP

# Tabela de decisão

|      |                                                       | 01  | 02                |
|------|-------------------------------------------------------|-----|-------------------|
| TC01 | O sistema está professor? <br> O que há de novo em dados? | Sim | Sim <br> Não <br> |
| TC02 | Adicionar ou corrigir dados incluídos?                | -   |                   |

#Especificação

## TC01

### Ambiente

* Professor estar cadastrado no sistema
* Nome do professor ser "Jamil" e registro ser 3171

### Procedimento

1. Seleciona a opção "Pesquisar Professor"
2. Fornece dados do professor
3. Seleciona a opção "Buscar"

### Valores

|      | Nome          | CBJ                           |
|------|---------------|-------------------------------|
| TC01 |Jamil          | 3171                          |

### Resultados

|      | Ação do sistema | 
|------|-----------------|
| TC01 |Retorna lista de possíveis professores buscados|

## TC02

### Ambiente

*Professor estar cadastrado no sistema?
*Nome do professor ser "Jamil" e registro ser 3171

### Procedimento

1. Seleciona a opção "Pesquisar Professor"
2. Fornece dados do professor
3. Seleciona a opção "Buscar"
4. Fornece dados do professor novamente
5. Seleciona a opção "Buscar"

### Valores

|      | Nome          | CBJ                           |
|------|---------------|-------------------------------|
| TC01 |Jamil          | 3173                          |

### Resultados

|      | Ação do sistema | 
|------|-----------------|
| TC01 |Informa que nenhum professor foi encontrado com os dados fornecidos|
