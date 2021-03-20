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
|  5. Representante direciona a solicitação para o técnico mais próximo do local de atendimento; |  6. Sistema registra a solicitação; <br> 7. Recebe os valores dos serviços prestados pelo Técnico; <br> 8. Envia para o representante analisar;  |
| 9. Analisa e aprova os valores do serviço;  |  10. Envia as opções de pagamento para o cliente; <br> 11. Recebe pagamento; <br> 12. Efetua pagamento ao Técnico; <br> 13. Recebe histórico do serviço realizado; <br> 14. Solicita avaliação do Cliente; <br> |
|  15. Recebe o feedback do atendimento; <br> 16. Representante finaliza o atendimento pelo sistema; | 17. Registra finalização;  |

### **Fluxos Alternativos**

|   |Fluxo alternativo - Passo 2 - Não existem solicitações pendentes|
| ------------------- | ------------------- |
|**Ações de Ator** | **Ações do Sistema**  |
| | 2. Sistema informa que não existem solicitações pendentes;<br> 3. Retorna ao menu principal; |

|   |Fluxo alternativo - Passo 5 - Local do serviço inválido|
| ------------------- | ------------------- |
|**Ações de Ator** | **Ações do Sistema**  |
| | 5. Sistema informa que o endereço não existe; <br> 6. Sistema pede para que o candidato entre em contato com o suporte; <br>  |

|  Célula de conteúdo |  Célula de conteúdo |
|  Célula de conteúdo |  Célula de conteúdo |