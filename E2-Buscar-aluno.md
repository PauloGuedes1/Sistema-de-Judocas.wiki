# Tabela de cenários

Número | Cenário
------ | ------
01     | FP
02     | FP+FA01+FP

# Tabela de decisão

|         |                                                                                   | 01       | 02                    |
|---------|-----------------------------------------------------------------------------------|----------|------------
| Decisão | Fornecer dados ao sistema sobre o aluno? <br> Encontrar aluno? <br>  | Sim <br> Sim| Sim <br> Não
| Ação    | Sistema retorna lista de aluno? <br> Sistema informa que nenhum aluno foi encontrado? | Sim <br> - | Não <br>Sim

# Especificação

## TC01

### Ambiente
* Aluno já estar cadastrado
* Nome do aluno ser "João"

### Procedimento
1. Preenche campo de busca

### Valores

|      	| Nome  	| CBJ 	|
|------	|-------	|-----	|
| TC01 	| Paulo 	| 123 	|

### Resultados

|      | Mensagem do sistema       |   
|------|---------------------------|
| TC01 | Sistema confirma filiação |   

## TC02

### Ambiente

* Aluno já estar cadastrado
* Nome do aluno ser "Paulo"

### Valores

|      	| Nome  	| CBJ 	|
|------	|-------	|-----	|
| TC01 	| Jhonny 	| 123 	|

### Resultados

|      | Mensagem do sistema       |   
|------|---------------------------|
| TC01 | Sistema informa que nenhum aluno foi encontrado|  
