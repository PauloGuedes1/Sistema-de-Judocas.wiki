Especificação

# 1 Introdução
## 1.1 Propósito
Este documento define os requisitos específicos para o Sistema para a Federação Piauiense de Judô e detalha as especificações das funcionalidades, capacidades, atributos críticos e outras características do sistema proposto. 
## 1.2 Escopo
O Sistema prosposto irá ajudar na parte adminstrativa da Federação Piauiense de Judô (FPIJ), sendo responsável por manter dados cadastrais de alunos e professores filiados à mesma, bem como das entidades e outras entidades que oferecem prática de Judô no estado do Piauí. Será responsável também por gerenciar e emitir a carteira de filiado da Federação. 
Atualmente a FPIJ já utiliza um pequeno banco de dados desenvolvido com a tecnologia Microsoft Access que armazena do registro dos filiados da federação. Este projeto visa realizar uma remodelagem do sistema existente e a migração dos dados já existentes, minimizando a inconsistência e a redundância de dados do sistema atual. 
## 1.3 Stakeholders Principais
Durante as entrevistas foram encontrados os seguites Stakeholders:<br>
•	Presidente da Federação Piauiense de Judô;<br>
•	Secretário da Federação Piauiense de Judô;<br>
•	Os atletas e professores filiados à Federação;<br>
## 1.4 Acrônimos e Abreviações 
<table>
<tr>
<th>Acrônimos/Abreviação</th>
<th>Termo Expandido</th>
</tr>
<tr>
<td>FPIJ</td>
<td>Federação Piauiense de Judô do Piauí</td>
</tr>
<tr>
<td>SGBD</td>
<td>Sistema Gerenciador de Banco de Dados</td>
</tr>
<tr>
<td>RF</td>
<td>Requisito Funcional</td>
</tr>
<tr>
<td>RNF</td>
<td>Requisito Não Funcional</td>
</tr>
<tr>
<td>Banco de Dados Embarcado</td>
<td>Banco de dados embutido na aplicação, sem a necessidade de uma instalação à parte</td>
</tr>
<tr>
<td>GUI</td>
<td>Interface Gráfica de Usuário (Graphic User Interface)</td>
</tr>
</table>

# 2. Restrições
## 2.1 Restrições de Equipe e Processo de Desenvolvimento 
Uma restrição é o fato de a equipe ser formada por apenas dois desenvolvedores, que ficaram responsáveis tanto pela parte de projeto do sistema, quanto pela administração do banco de dados e pela implementação do sistema.  
## 2.2 Restrições Ambientais e de Tecnologia 
Pelo fato de a Federação não poder bancar os custos da compra de ambientes integrados para desenvolvimento e sistemas de gerenciamento de banco de dados proprietários, a implementação do sistema proposto deverá ser baseada em software livre. 
## 2.3 Restrições de Entrega e Implantação 
Deve-se preferencialmente optar pela utilização de um SGBD embarcado, evitando assim que o usuário tenha necessidade de instalar e configurar o mesmo além da própria instalação da aplicação. 
# 3. Riscos
## 3.1 Riscos Tecnológicos 
O principal risco é a migração de dados, sujeita a conflitos de generalização (quando um atributo ou classe assume valor de muitos atributos ou representa várias classes em outro banco de dados) e conflitos de tipos de dados (um tipo de dado difere de outro tipo de dado do atributo com mesmo significado em outro banco de dados). A aplicação atual é totalmente baseada no Microsoft Access que é uma tecnologia proprietária. O Sistema proposto deverá utilizar um Sistema Gerenciador de Banco de Dados (SGBD) livre que melhor se adeque ao problema. As adaptações podem representar também riscos no que diz respeito ao prazo de entrega. 
## 3.2 Riscos de Habilidades e Recursos 
Apesar do time de desenvolvedores ter familiaridade com Java, existe o fato de não terem antes executado migração de dados de tabelas não normalizadas. 
# 4. Requisitos Funcionais 
## 4.1 Funcionalidades Principais 
### 4.1.1 Características Essenciais 
•	Cadastro de Alunos (Inserção, Atualização, Busca e Deleção) <br>
•	Cadastro de Professores (Inserção, Atualização, Busca e Deleção)<br> 
•	Cadastro de Entidades (Inserção, Atualização, Busca e Deleção) 
### 4.1.2 Características de Alto Valor 
•	Emissão de relatórios de Alunos, Entidades e Professores <br>
•	Emissão da Carteira de Filiado <br>
•	Relatório de aniversariantes do mês 
## 4.2 Atores 
<table>
<tr>
<th>Nome do Ator</th>
<th>Descrição</th>
</tr>
<tr>
<td>Secretário</td>
<td>Responsável pela utilização direta do sistema, cadastrando aluno, professores, entidades e emitindo carteira de filiados</td>
</tr>
<tr>
<td>Professor</td>
<td>Informa seus dados para que o secretário possa cadastrá-lo; Recebe a carteira de filiado gerada pelo sistema;</td>
</tr>
<tr>
<td>Aluno</td>
<td>Informa seus dados para que o secretário possa cadastrá-lo; Recebe a carteira de filiado gerada pelo sistema.</td>
</tr>
</table>

### 4.2.1 Ator: Secretário
Esta pessoa é responsável pela utilização direta do sistema, cadastrando alunos, professores, entidades e emitindo carteira de filiados. 
A esta pessoa não é necessário ter um alto grau de escolaridade, bastando um grau equivalente ao Ensino Médio. Mas é preciso que tenha familiaridade com o sistema operacional Microsoft Windows, além de habilidades de digitação. Esta pessoa será treinada para utilizar o sistema.

### 4.2.2 Ator: Professor

Esta pessoa não irá interagir diretamente com o sistema. É responsável por informar os dados para que o Secretário possa cadastrá-lo no sistema e receber a carteira assim gerada.
### 4.2.3 Ator: Aluno

Esta pessoa não irá interagir diretamente com o sistema. É responsável por informar os dados para que o Secretário possa cadastrá-lo no sistema e receber a carteira assim gerada.
## 4.3 Casos de Uso
<table>
<tr>
<th>Nome do Caso de Uso</th>
<th>Prioridade</th>
<th>N°</th>
<th>Descrição</th>
</tr>
<tr>
<td>Adicionar Aluno</td>
<td>E</td>
<td>1</td>
<td>Este caso de uso permite ao Secretário adicionar um novo aluno no sistema</td>
</tr>
<tr>
<td>Atualizar Aluno</td>
<td>E</td>
<td>2</td>
<td>Este caso de uso permite ao Secretário atualizar os dados de um aluno</td>
</tr>
<tr>
<td>Apagar Aluno</td>
<td>E</td>
<td>3</td>
<td>Este caso de uso permite ao Secretário apagar do sistema o registro de um aluno</td>
</tr>
<tr>
<td>Buscar Aluno</td>
<td>E</td>
<td>4</td>
<td>Este caso de uso permite ao Secretário buscar dados de alunos a partir de seu número de resgistro</td>
</tr>
<tr>
<td>Adicionar Professor</td>
<td>E</td>
<td>5</td>
<td>Este caso de uso permite ao Secretário adicionar um novo professor no sistema</td>
</tr>
<tr>
<td>Atualizar Professor</td>
<td>E</td>
<td>6</td>
<td>Este caso de uso permite ao Secretário atualizar os dados de um professor</td>
</tr>
<tr>
<td>Apagar Professor</td>
<td>E</td>
<td>7</td>
<td>Este caso de uso permite ao Secretário apagar do sistema o registro de um professor</td>
</tr>
<tr>
<td>Buscar Professor</td>
<td>E</td>
<td>8</td>
<td>Este caso de uso permite ao Secretário buscar dados de professor a partir de seu número de registro</td>
</tr>
<tr>
<td>Adicionar Entidade</td>
<td>E</td>
<td>9</td>
<td>Este caso de uso permite ao Secretário adicionar uma nova entidade no sistema</td>
</tr>
<tr>
<td>Atualizar Entidade</td>
<td>E</td>
<td>10</td>
<td>Este caso de uso permite ao Secretário atualizar os dados de uma entidade</td>
</tr>
<tr>
<td>Apagar Entidade</td>
<td>E</td>
<td>11</td>
<td>Este caso de uso permite ao Secretário apagar do sistema o registro de uma entidade</td>
</tr>
<tr>
<td>Buscar Entidade</td>
<td>E</td>
<td>12</td>
<td>Este caso de uso permite ao Secretário buscar dados de uma entidade a partir de seu CNPJ</td>
</tr>
<tr>
<td>Emitir Relatórios</td>
<td>E</td>
<td>13</td>
<td>Permite emitir relatórios referentes a Alunos, Professores e Entidades</td>
</tr>
<tr>
<td>Emitir Carteira de Filiado</td>
<td>E</td>
<td>14</td>
<td>Permite emissão de primeira ou segunda via da carteira de filiado(Professor ou Aluno)</td>
</tr>
<tr>
<td>Relatório de Aniversariantes do Mês</td>
<td>E</td>
<td>15</td>
<td>Permite a emissão de relatório do filiados que aniversariam no mês corrente</td>
</tr>
</table>

## 4.4 Aplicações
<table>
<tr>
<th>Nome da Aplicação</th>
<th>Descrição</th>
<th>Casos de Uso</th>
</tr>
<tr>
<td>FPIJ-App</td>
<td>Aplicação desktop para gerenciar as  transações de inserção, edição, busca e deleção de Filiados e Entidades.</td>
<td>Utiliza os Casos de Uso: E1, E2, E3, E4, E5, E6, E7, E8, E9, E10, E11, E12, H13, H14, H15</td>
</tr>
</table>

## 4.5 Requisitos detalhados de Casos de Uso
### 4.5.1 FPIJ-App – Requisitos
Esta seção lista todos os requisitos detalhados para FPIJ-App
<table>
<tr>
<th>Cód. do Requisito</th>
<th>Descrição</th>
</tr>
<tr>
<td>E1-1</td>
<td>O Sistema deve permitir ao Secretário inserir, buscar, editar e deletar Alunos</td>
</tr>
<tr>
<td>E2-1</td>
<td>Sistema deve permitir ao Secretário inserir, buscar, editar e deletar Professores</td>
</tr>
<tr>
<td>E3-1</td>
<td>Sistema deve permitir ao Secretário inserir, buscar, editar e deletar Entidades</td>
</tr>
</table>

# 5. Requisitos Não-Funcionais
Este Sistema não demanda grande capacidade de processamento