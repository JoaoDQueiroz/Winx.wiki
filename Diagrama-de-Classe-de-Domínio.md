# Diagrama:

![](https://github.com/JoaoDQueiroz/Winx/blob/main/wiki_images/DiagramaDeClassesDeDomínio.png)

## Substantivos:
-
- Aparelho
- Valor do serviço
- Conserto
- Técnico
- Representante


##  Dicionário - Identidade Conceitual das Classes
### Pessoa

A classe Pessoa é composta pelos principais atributos de todos atores do sistema (cliente, representante e técnico)  

| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  Nome |  Nome completo da pessoa |
|  CPF |  Cadastro de Pessoa Física |
| Telefone | Telefone para contato |
| Endereço | Endereço residencial |
| E-mail | E-mail de acesso ao sistema |
| Senha | Senha cadastrada para acesso |

### Cliente

Classe-filha de Pessoa, portanto herda seus atributos.

**Multiplicidades da classe Cliente:**
* Um ou muitos clientes podem fazer uma solicitação, porém uma solicitação é exclusiva de apenas um cliente.
* Um ou muitos clientes podem fazer um agendamento, porém um agendamento com data, hora e endereço específico é exclusivo de apenas um cliente.
* Um ou muitos clientes 

### Representante 

Classe-filha de Pessoa, portanto herda seus atributos.

### Técnico 

Classe-filha de Pessoa, portanto herda seus atributos.

### Solicitação 
Classe Solicitação consta as informações do endereço,tipo do aparelho, descrição e o código da solicitação 

| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  Endereço |  Como o endereço do cadastro do cliente pode ser diferente do endereço em que ele deseja o reparo do aparelho, esse atributo representa o endereço em que o cliente necessita da visita técnica. |
|  Tipo do Aparelho |  Como existem vários tipos de aparelhos, esse atributo representa o tipo do aparelho. |
|  Descrição | Nesse atributo o cliente descreve o problema com o máximo de detalhes desde se o aparelho é de uso comercial ou residencial e o problema especificado. |
|  Cód_Solicitação |  Cada solicitação contém um código para podermos fazer referências, enviar ao técnico responsável e cobrar do cliente no final da solicitação.|

**Multiplicidades da classe Solicitação:**


### Agendamento 
Classe Agendamento consta as informações de data(dia, mês e ano) e hora do agendamento da visita técnica.

| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  Data |  Dia, mês e ano do dia agendado para a visita técnica. |
|  Hora |  Horário agendado para a visita técnica. |

**Multiplicidades da classe Agendamento:**


### Pagamento - Matheus

| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  Valor Total | Atributo que contém o valor total que será pago pelo cliente, referente ao serviço prestado.   |
| Forma |  Esse atributo representa o formato de pagamento que o cliente irá usar , podendo ser no cartão ou em dinheiro. |


### Serviço - Matheus
| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  Valor | Nesse atributo consta o valor proposto pelo técnico, segundo o serviço que foi executado.   |
| Descrição | Atributo no qual há um relatório detalhado de todas ações técnicas que foram feitas pelo técnico durante a manutenção do aparelho. |