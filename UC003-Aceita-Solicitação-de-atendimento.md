**Aluna:** Gisely Garcia Pereira Souza

**TIA:** 41903511

**Especificação do processo de aceitar solicitação de atendimento**

## Caso de aceita solicitação - Visão Técnico
| Identificador  |  UC003  |
| ------------------- | ------------------- |
|  Nome |  Aceita solicitação |
|  Atores |  Técnico |
|  Sumário |  Liberar a visita no cliente de um técnico da Winx Assistência Técnica |
|  Complexidade |  Média |
|  Pré condições |  Formulário com dados dados do cliente preenchido |
|  Pós condições |  Célula de conteúdo |
|  Ponto de Inclusão |  Célula de conteúdo |
|  Pontos de Extensão |  Célula de conteúdo |

## Fluxo Principal

| Ações do Ator  | Ações do Sistema  |
| ------------------- | ------------------- |
| |  1. Sistema encaminha endereço do cliente e datas para o técnico escolher. |
|  2. Técnico escolhe data para realizar a visita e envia ao sistema. |  3. Sistema confirma e envia ao técnico documento de confirmação com dados completos do cliente. |
|  4. Recebe dados completos do cliente. <br> 5. Desloca até o endereço informado.<br>6. Informa ao cliente qual será o reparo necessário, peças e valor do atendimento. <br> 7. Envia no sistema o orçamento. |  8. Recebe o orçamento. |
|  9. Realiza o reparo. <br> 10. Encaminha via sistema o serviço feito. |  11. Sistema envia ao cliente opções de pagamento on-line. <br> 12. Recebe o pagamento. <br> 12. Efetua pagamento ao técnico. |
|  14. Recebe pagamento. <br> 14. Finaliza serviço pelo sistema. |  Célula de conteúdo |
|  Pós condições |  Célula de conteúdo |
|  Ponto de Inclusão |  Célula de conteúdo |
|  Pontos de Extensão |  Célula de conteúdo |

## Fluxos Alternativos:

Cliente não está no endereço registrado.

| Ações do ator   |  Ações do sistema  |
| ------------------- | ------------------- |
|  5. Técnico não encontra ninguém no endereço informado na solicitação.<br> 6. Informa o ocorrido no sistema. |  7. Localiza número cadastrado e tenta contato por telefone com o cliente.<br> 8. Sistema não consegue retorno do cliente. <br> 9. Informa o técnico que a solicitação foi cancelada. |
|  10. Finaliza o chamado com observações explicando porque não efetuou o serviço. |  11. Registra o ocorrido no perfil do cliente. <br> 12. Envia alerta ao cliente. |