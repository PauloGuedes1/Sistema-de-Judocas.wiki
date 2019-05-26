Número | Cenário
------ | ------
01     | FP
02     | FP+FA01+FP

# Tabela de decisão

|         |                                                                                   | 01       | 02                    |
|---------|-----------------------------------------------------------------------------------|----------|------------
| Decisão |Fornecer dados ao sistema sobre entidade? <br> Encontrar entidade? <br>  | Sim <br> Sim| Sim <br> Não
| Ação    | Sistema retorna lista de entidades? <br> Sistema informa que nenhuma entidade foi encontrada? | Sim <br> - | Não <br>Sim

# Especificação

## TC01

### Ambiente
* Entidade já estar cadastrada

### Procedimento
1. Preenche campo de busca

### Valores

|      	| Nome  	| 
|------	|-------	|
| TC01 	| Judocas Brasil| 

### Resultados 

|      | Mensagem do sistema       |   
|------|---------------------------|
| TC01 | Sistema confirma busca |   

## TC02

### Ambiente
* Entidade já estar cadastrada

### Procedimento
1. Preencher campo de busca
2. Esperar resposta do sistema

### Valores

|      	| Nome  	| 
|------	|-------	|
| TC01 	| Judocas BR| 

### Resultados 

|      | Mensagem do sistema       |   
|------|---------------------------|
| TC01 | Sistema informa que nenhuma entidade foi encontrada|
