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
| Decisão | Secretário sabe o nome da entidade?<br>  Dados inválidos foram fornecidos? <br> Dados obrigatórios foram todos fornecidos? <br> | Sim <br>  - <br> - <br> | Não <br>  - <br> - <br> | Sim <br> Sim <br> - <br>   | Sim <br>  Não <br> Sim <br> |
| Ação    | Seleciona opção buscar? <br> Corrige dados? <br> Fornece mais dados?                                                | Não <br> - <br> - <br>  | Sim <br> - <br> - <br>  | Não <br> Sim <br> - <br>            | Não <br> Não <br> Sim <br>  | 

# Especificação

## TC01

### Ambiente

* Entidade já estar cadastrada

### Procedimento

1. Selecionar opção "atualizar entidade"
2. Fornecer o nome da entidade
3. Fornecer novos dados
4. Selecionar a opção "atualizar dados"

### Valores

|      | Nome          |Nome - Novo                          |
|------|---------------|-------------------------------|
| TC01 |Judocas Brasil        | Judocas BR                          |

### Resultados 

|      | Nome da entidade         |Nome - Novo                          |
|------|---------------|-------------------------------|
| TC01 |Judocas BR        | Dados foram atualizados                         |

# TC02

### Ambiente

* Entidade já estar cadastrado
* O secretário não sabe o nome da entidade

### Procedimento

1. Selecionar opção "procurar entidade"
2. Fornece dados
3. Seleciona "buscar"
4. Seleciona entidade desejada

### Valores

|      | Ação do sistema          |
|------|---------------|
| TC01 |Retorna lista de possíveis Entidades | 

### Resultados 

|      | Nome da entidade         |Nome - Novo                          |
|------|---------------|-------------------------------|
| TC01 |Judocas BR        | Dados foram atualizados                         |

# TC03

### Ambiente

* Entidade já estar cadastrada

### Procedimento

1. Selecionar opção "atualizar entidade"
2. Fornece nome de registro de entidade
3. Fornece novos dados da entidade
4. Seleciona a opção "atualizar dados"
5. Fornece número de registro da entidade
6. Fornece novos dados corrigidos da entidade
7. Seleciona a opção "atualizar dados"

### Valores

|      | Nome          | Nome-Novo |
|------|---------------| --------- |
| TC02 |Judocas Brasil | Judocas BR |

### Resultados 

|      | Nome da entidade         |Mensagem do sistema                          |
|------|---------------|-------------------------------|
| TC03 |Judocas BR        | Atualização dos dados                         |
| TC03 | 321              | Informa que dados inválidos foram fornecidos |

# TC04 

### Ambiente

* Entidade já estar cadastrada

### Procedimento

1. Selecionar opção "atualizar entidade"
2. Fornece nome de registro de entidade
3. Fornece novos dados da entidade
4. Seleciona a opção "atualizar dados"
5. Fornece número de registro da entidade
6. Fornece novos dados corrigidos da entidade
7. Seleciona a opção "atualizar dados"

### Valores

|      | Nome          | Nome-Novo |
|------|---------------| --------- |
| TC02 |Judocas Brasil | Judocas BR |

### Resultados 

|      | Nome da entidade         |Mensagem do sistema                          |
|------|---------------|-------------------------------|
| TC04 |Judocas BR        | Confirma atualização dos dados                         |
| TC04 |               | Informa que dados obrigatórios não foram fornecidos |

