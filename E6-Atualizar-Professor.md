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
| Decisão | Secretário sabe o número de registro de professor?<br>  Dados inválidos foram fornecidos? <br> Faltaram ser fornecidos dados obrigatórios? <br> | Sim <br>  - <br> - <br> | Não <br>  - <br> - <br> | Sim <br> Sim <br> - <br>   | Sim <br>  Não <br> Sim <br> |
| Ação    | Atualizar dados do professor? <br> Corrige dados inválidos? <br> Fornece dados que faltaram?                                                | Sim <br> - <br> - <br>  | Não <br> - <br> - <br>  | Sim <br> Sim <br> - <br>            | Sim <br> Não <br> Sim <br>  | 

# Especificação

## TC01

### Ambiente

* Professor estar cadastrado no sistema
* Informações do professor serem nome como Jamil, registro 3171, data-nascimento 14/10/1950, telefone 1 ser (11) 1234-5678, telefone 2 96860-1612, CPF 301.886.577-69, RG 43.167.887-9, Endereço Rua Consolação, 2333, Centro, São Paulo.

### Procedimento

1. Seleciona opção "atualizar professor"
2. Fornecer número CBJ do professor
3. Fornecer novos dados do professor
4. Selecionar a opção "atualizar dados"

|      | Nome  | CBJ | CPF            | E-mail          | Data-Nascimento | RG           | Órgão | Fone 1        | Fone 2     |
|------|-------|-----|----------------|-----------------|-----------------|--------------|-------|---------------|------------|
| TC01 | Jamilson | 3171 | 301.886.577-69 | jamilson@knj.com | 14/10/50       | 43.167.887-9 | SSP   | (11)1234-5678 | 96860-1612 |

### Resultados

|      |  Mensagem do sistema           |
|------| -------------------------------|
| TC01 | Confirma atualização de dados  |

## TC02

### Ambiente

* Professor estar cadastrado no sistema
* Informações do professor serem nome como Jamil, registro 3171, data-nascimento 14/10/1950, telefone 1 ser (11) 1234-5678, telefone 2 96860-1612, CPF 301.886.577-69, RG 43.167.887-9, Endereço Rua Consolação, 2333, Centro, São Paulo.

### Procedimento 
1. Selecionar opção "atualizar professor"
2. Fornece número de registro do professor
3. Fornece novos dados
4. Seleciona "atualizar dados"

|      | Nome  | CBJ | CPF            | E-mail          | Data-Nascimento | RG           | Órgão | Fone 1        | Fone 2     |
|------|-------|-----|----------------|-----------------|-----------------|--------------|-------|---------------|------------|
| TC01 | Jamil | 3171 | 301.886.577-69 | jamil@knj.com | 14/10/50       | 43.167.887-9 | SSP   | (11)1234-5678 | 96860-1612 |

### Resultados

|      |  Mensagem do sistema           |
|------| -------------------------------|
| TC01 | retorna lista de possíveis professores  |

## TC03

### Ambiente

* Professor estar cadastrado no sistema
* Informações do professor serem nome como Jamil, registro 3171, data-nascimento 14/10/1950, telefone 1 ser (11) 1234-5678, telefone 2 96860-1612, CPF 301.886.577-69, RG 43.167.887-9, Endereço Rua Consolação, 2333, Centro, São Paulo.

### Procedimento
1. Seleciona opção "atualizar professor"
2. Fornecer número CBJ do professor
3. Fornecer novos dados do professor
4. Selecionar a opção "atualizar dados"
5. Fornece número de registro do professor
6. Fornece novos dados corrigidos do professor
7. Seleciona a opção "atualizar dados"

|      | Nome  | CBJ | CPF            | E-mail          | Data-Nascimento | RG           | Órgão | Fone 1        | Fone 2     |
|------|-------|-----|----------------|-----------------|-----------------|--------------|-------|---------------|------------|
| TC01 | Jamil | jaknj | 301.886.577-69 | jamil@knj.com | 14/10/50       | 43.167.887-9 | SSP   | (11)1234-5678 | 96860-1612 |

### Resultados

|      |  Mensagem do sistema           |
|------| -------------------------------|
| TC01 | Informa que dados inválidos foram fornecidos |

## TC04

### Ambiente

* Professor estar cadastrado no sistema
* Informações do professor serem nome como Jamil, registro 3171, data-nascimento 14/10/1950, telefone 1 ser (11) 1234-5678, telefone 2 96860-1612, CPF 301.886.577-69, RG 43.167.887-9, Endereço Rua Consolação, 2333, Centro, São Paulo.

### Procedimento
1. Seleciona opção "atualizar professor"
2. Fornecer número CBJ do professor
3. Fornecer novos dados do professor
4. Selecionar a opção "atualizar dados"
5. Fornece número de registro do professor
6. Fornece novos dados do professor, inclusive os obrigatórios
7. Seleciona a opção "atualizar dados"

|      | Nome  | CBJ | CPF            | E-mail          | Data-Nascimento | RG           | Órgão | Fone 1        | Fone 2     |
|------|-------|-----|----------------|-----------------|-----------------|--------------|-------|---------------|------------|
| TC01 | Jamil |  | 301.886.577-69 | jamil@knj.com | 14/10/50       | 43.167.887-9 | SSP   | (11)1234-5678 | 96860-1612 |

### Resultados

|      |  Mensagem do sistema           |
|------| -------------------------------|
| TC01 | Informa que dados obrigatórios não foram fornecidos |

