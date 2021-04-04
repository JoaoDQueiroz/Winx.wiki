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
### Pessoa - João
Descrição:
### Cliente - João 
Descrição:
### Representante - João
Descrição:
### Técnico - João
Descrição:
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