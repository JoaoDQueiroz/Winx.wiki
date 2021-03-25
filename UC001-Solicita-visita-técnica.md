**Aluno:** Matheus Oliveira Silvestre
<BR>**TIA:** 31989985


### **Caso de solicita visita - Visão Cliente**
| Identificador  |  UC001  |
| ------------------- | ------------------- |
|  Nome |  Solicita Visita; |
|  Atores |  Cliente (Principal); |
|  Sumário |  Permitir Cliente realizar solicitação de visita técnica no aplicativo Winx Assistência Técnica; |
|  Complexidade | Média|
|  Pré condições |  Formulário para cadastro é exibido; |
|  Pós condições |  Dados do cliente são armazenados, <br> Solicitação é registrada; |
|  Pontos de Inclusão |  Não há |
|  Pontos de Extensão |  Não há |

### **Fluxo Principal**
| Ações do Ator |  Ações do Sistema  |
| ------------------- | ------------------- |
|  1. Cliente informa dados como CPF e e-mail para realização do cadastro e solicita visita técnica; |  2. Sistema busca por e-mail ou CPF no banco de dados para verificar se já existe cadastro;<br>3. Sistema exibe formulário com identificação do cliente (Nome completo, endereço residencial ou comercial, modelo do aparelho danificado); |
| 4. Cliente preenche formulário e envia; | 5. Sistema valida dados preenchidos e armazena; <br> 6. Sistema avalia nível de prioridade da solicitação; <br>  7. Sistema verifica e disponibiliza agenda com datas livres para o atendimento;  |
| 8. Cliente seleciona data do atendimento e submete; |  9. Sistema recebe data escolhida pelo cliente e disponibiliza ordem de atendimento para os técnicos;<br> 10. Sistema recebe confirmação de atendimento do técnico e envia juntamente com a data para o cliente; |
| 11. Cliente recebe confirmação com a data de atendimento e informações sobre o técnico responsável(Por e-mail ou no APP);|12. Sistema Registra solicitação; |
|  13. Cliente recebe cobrança; <br> 14. Cliente efetua pagamento; <br> 15. Cliente recebe solicitação de avaliação e avalia serviço; |16. Sistema Registra Avaliação;   |



### **Fluxos Alternativos**

|   |Fluxo alternativo - Passo 2 - Cliente já está cadastrado|
| ------------------- | ------------------- |
|**Ações de Ator** | **Ações do Sistema**  |
| | 2. Sistema informa que cliente já está cadastrado no sistema;<br> 3. Sistema volta para página de Login;<br> |


|   |Fluxo alternativo - Passo 5 - Dados inválidos ou não informados|
| ------------------- | ------------------- |
|**Ações de Ator** | **Ações do Sistema**  |
| | 5. Sistema informa que existem campos do formulário incoerentes e os sinaliza;<br> 6. Sistema volta para o passo 4;<br> |

|   |Fluxo alternativo - Passo 14 - Cliente não efetua pagamento|
| ------------------- | ------------------- |
|**Ações de Ator** | **Ações do Sistema**  |
| | 14. Sistema registra que o pagamento não foi efetuado;<br> 15. Sistema volta para o passo 13;<br> |




