**Aluna:** Gisely Garcia Pereira Souza

**TIA:** 41903511

**Especificação do processo de aceitar solicitação de atendimento**

## Caso de aceita solicitação - Visão Técnico
| Identificador  |  UC003  |
| ------------------- | ------------------- |
|  Nome |  Aceita solicitação |
|  Atores |  Técnico |
|  Sumário |  Recebe solicitação aprovada pela Winx Assistência Técnica |
|  Complexidade |  Média |
|  Pré condições |  Solicitação aprovada e pendente pelo Sistema Winx. |
|  Pós condições |  Serviço de reparo realizado. <br> Pagamento recebido. |
|  Ponto de Inclusão |  Não há |
|  Pontos de Extensão |  Não há |

## Fluxo Principal

| Ações do Ator  | Ações do Sistema  |
| ------------------- | ------------------- |
| |  1. Sistema encaminha endereço do cliente e data pré definida para um técnico disponível; |
|  2. Técnico recebe ordem de atendimento; |  3. Sistema envia ao técnico documento de confirmação com dados completos do cliente; |
|  4. Recebe dados completos do cliente; <br> 5. Desloca até o endereço informado;<br>6. Informa ao cliente qual será o reparo necessário, peças e valor do atendimento; <br> 7. Realiza o reparo;<br> 8. Encaminha via sistema o serviço feito com valores; |  9. Recebe os valores detalhados pelo técnico; <br> 10. Avalia e aprova se serviços e valores estão compatíveis com o serviço feito; <br> 11. Sistema envia ao cliente opções de pagamento on-line; <br> 12. Recebe o pagamento; <br> 13. Efetua pagamento ao técnico; |
|  14. Recebe pagamento; <br> 15. Finaliza serviço pelo sistema; |   |


## Fluxos Alternativos:

|Fluxo alternativo - Passo 5 - Cliente não está no endereço registrado.   ||
| ------------------- | ------------------- |
| Ações do ator   |  Ações do sistema  |
|  5. Técnico não encontra ninguém no endereço informado na solicitação;<br> 6. Informa o ocorrido no sistema; |  7. Localiza número cadastrado e tenta contato por telefone com o cliente;<br> 8. Sistema não consegue retorno do cliente; <br> 9. Informa o técnico que a solicitação foi cancelada; |
|  10. Finaliza o chamado com observações explicando porque não efetuou o serviço; |  11. Registra o ocorrido no perfil do cliente; <br> 12. Envia alerta ao cliente; |

|Fluxo alternativo - Passo 5 - Técnico não pode comparecer no dia da visita.   ||
| ------------------- | ------------------- |
|**Ações de Ator** | **Ações do Sistema**  |
|5. Técnico informa no sistema que não poderá comparecer no dia do atendimento agendado. |6. Volta para o passo 1.  |

