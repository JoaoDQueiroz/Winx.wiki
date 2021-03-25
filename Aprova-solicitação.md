**Aluno:** João Vitor Duarte Queiroz

**TIA:** 41930096

**Especificação do processo de aprovação de solicitação.**

### **Caso de Aprova solicitação - Visão Sistema**


|   |  Aprova Solicitação  |
| ------------------- | ------------------- |
|  **Identificador** |  **UC002** |
|  Nome | Aprova Solicitação  |
|  Atores | Winx Assistência Técnica (Principal); <br> Representante Winx;  |
|  Sumário | Aprovar solicitação de atendimento feita por um cliente e disponibilizar serviço para um técnico da Winx Assistência Técnica  |
|  Complexidade | Alta  |
|  Pré condições | Deve existir pelo menos uma solicitação de atendimento feita por um cliente   |
|  Pós condições | Solicitação de atendimento é aprovada; <br> A solicitação de atendimento é enviada para um técnico; |
|  Pontos de Inclusão |  Não há |
|  Pontos de Extensão |  Não há |

### **Fluxo Principal**

| Ações do Ator |  Ações do Sistema  |
| ------------------- | ------------------- |
|  1. Representante da Winx busca por solicitações pendentes;  |  2. Sistema exibe as solicitações de atendimento pendentes por nível de prioridade;  |
|  3. Representante escolhe a solicitação com maior prioridade; |  4. Sistema exibe informações detalhadas da solicitação; |
|  5. Representante direciona a solicitação para o técnico mais próximo do local de atendimento; |  6. Sistema registra a solicitação; <br> 7. Sistema recebe os valores dos serviços prestados pelo Técnico; <br> 8. Sistema envia para o representante analisar;  |
| 9. Representante analisa e aprova os valores do serviço;  |  10. Sistema envia as opções de pagamento para o cliente; <br> 11. Sistema recebe pagamento; <br> 12. Sistema efetua pagamento ao Técnico; <br> 13. Sistema recebe histórico do serviço realizado; <br> 14. Sistema solicita avaliação do Cliente; <br> |
|  15. Representante recebe o feedback do atendimento; <br> 16. Representante finaliza o atendimento pelo sistema; | 17. Sistema registra finalização;  |

### **Fluxos Alternativos**

|   |Fluxo alternativo - Passo 2 - Não existem solicitações pendentes|
| ------------------- | ------------------- |
|**Ações de Ator** | **Ações do Sistema**  |
| | 2. Sistema informa que não existem solicitações pendentes;<br> 3. Sistema retorna ao menu principal; |

| Fluxo alternativo - Passo 9 - Os valores não condizem com o tipo de serviço prestado  | |
| ------------------- | ------------------- |
|**Ações de Ator** | **Ações do Sistema**  |
| 9. Representante informa ao sistema que o valor não condiz com o serviço prestado; | 10. Sistema solicita ao técnico mais detalhes sobre os serviços, tais como: notas fiscais; |
|  11. Representante recebe os comprovantes fornecidos; <br> 12. Representante envia valor do serviço ratificado ao sistema; |  13. Sistema segue para o passo 10; |
