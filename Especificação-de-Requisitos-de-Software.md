# Diagrama Casos de Uso

![](https://i.imgur.com/DKRjQQo.png)


***


# Regras de Negócio
| Número  |  Regra de Negócio  |
| ------- | ------------------ |
|   RN1   |  A transportadora é responsável pela entrega, e confirmação do pedido no sistema da TGIF. |
|   RN2   |  Pedidos com pagamento não validado ou em caso de falta no estoque serão cancelados e avisado ao cliente. |
|   RN3   |  Dados do pedido do cliente serão compartilhados com a loja que foi realizado o pedido, e a transportadora para entrega do produto. |
|   RN4   |  Pedidos só serão enviados para transporte após o pagamento realizado pelo cliente da loja X e a validação no sistema da empresa TGIF. |
|   RN5   |  A loja que foi realizada a compra do produto, fica responsável pela separação do pedido e entrega para a transportadora.|
|   RN6   |  A TGIF é apenas uma intermediadora no processo.|
|   RN7   |  O Cliente necessita cadastrar uma conta no sistema da TGIF.|

# Histórico de Revisão
| Data | Versão | Descrição | Autor |
| ---- | ------ | --------- | ----- |
| 26/09/2021 | 1.0 | Especificação do Cenário | Luan Lemos |

# Casos de Realiza Pedido - Visão Cliente
| X | Y |
| ------- | ------------------ |
|   Identificador   | UC001 |
|   Nome   | Realiza o Pedido |
|   Atores   | Cliente (principal) | 
|   Sumário   | Permitir ao cliente realizar pedidos no sistema TGIF. |
|   Complexidade   | Alta |
|   Regras de Negócio   | RN2, RN4 & RN7 |
|   Pré-condições   | Possuir uma conta na TGIF |
|   Pós-condições   | Cadastrar um cartão e realizar um pedido; feedbacks ao cliente durante o processo |
|   Pontos de Inclusão   | Não há |
|   Pontos de Extensão  | Não há |

# Fluxo Principal
| Ações do Ator | Ações do Sistema |
| ------------- | ---------------- | 
| 1. Cliente informa seus dados para prosseguir com o login | 2. Sistema verifica se os dados estão corretos |
|                                                           | 3. O sistema exibe a tela inicial de acordo com os interesses do cliente nos ultimos meses|
| 4. Cliente pesquisa e seleciona o que quer comprar        | 5. O sistema valida a solicitação e adiciona os produtos ao carrinho|
|                                                           | 6. O sistema reserva o produto, valida e armazena os dados do pedido.|
|                                                           | 7. O sistema solicita informações para entrega do produto (CEP, complemento, etc)|
| 8. O cliente insere as informações solicitadas            | 9. Validação e exibição das informações de endereço |
|                                                           | 10. Calculo do frete e opções de envio|
|                                                           | 11. O sistema retorna as opções para o cliente|
| 12. O Cliente seleciona uma das opções disponíveis        | 13. O sistema valida a seleção e gera dados do envio |
|                                                           | 14. Exibição das opções de pagamento |
| 15. Seleção da opção de pagamento por parte do cliente    | 16. Sistema valida a opção |
|                                                           | 17. Sistema solicita a inserção dos dados para pagamento do pedido e pergunta se deseja salvar informações para futuras transações |
| 18. Cliente realiza o pagamento e seleciona se deseja salvar informações                          | 19. O Sistema da TGIF valida o pagamento |
|                                                           | 20. Ocorre o envio do estado do pedido para o cliente

# Fluxos Alternativos
### Etapa 2 - Senha Inválida
| Ações do Ator | Ações do Sistema |
| ------------- | ---------------- | 
|               | 2. Informa ao usuário que a senha está incorreta |
|               | 3. Exibe a opção para redefinir a senha |
| 4. Ocorre a seleção da opção | 5. Sistema envia uma mensagem para o email do cliente cadastrado com um link para trocar a senha.
| 6. O cliente acessa o link que lhe foi disponibilizado e insere nova senha | 7. Ocorre validação da senha para ela não ser igual à uma senha inserida anteriormente|
|               | 8. O sistema solicita então que o cliente coloque seus novos dados para se logar |
|               | 9. Caso validado, o processo continua para a etapa 3 em diante.|

### Etapa 2 - Dados não encontrados
| Ações do Ator | Ações do Sistema |
| ------------- | ---------------- | 
|               | 2. Informa ao usuário que os dados não estão cadastrados no sistema |
|               | 3. Sugere ao cliente se direcionar para a página de cadastro, para enfim registrar seus dados no sistema |
| 4. Preenche os dados necessários de cadastro | 5. Valida e armazena os novos dados |
|               | 6. O processo continua para a etapa 3 em diante... |

### Etapa 9 - Informação de entrega não válidada
| Ações do Ator | Ações do Sistema |
| ------------- | ---------------- | 
|               | 9. Informa ao cliente que o CEP ou complementos inseridos não podem ser validados |
|               | 10. Solicita ao cliente para que insira o CEP ou complementos novamente |
|               | 11. O processo continua para a etapa 10 em diante |

### Etapa 19 - Pagamento não validado
| Ações do Ator | Ações do Sistema |
| ------------- | ---------------- |
|               | 19. O sistema informa que os dados inseridos para pagamento não foram validados |
|               | 20. Liberação dos produtos que antes estavam reservados para o cliente |
|               | 21. Envio de uma mensagem ao cliente, informando que seu pedido foi cancelado e para tentar realizar a compra novamente |         


***
                    
# Histórico de Revisão
| Data | Versão | Descrição | Autor |
| ---- | ------ | --------- | ----- |
| 26/09/2021 | 1.0 | Especificação do Cenário | Jones Czinczel |

# Casos de Solicita Transporte - Visão TGIF - Transportadora
| X | Y |
| ------- | ------------------ |
|   Identificador   | UC002 |
|   Nome   | Solicita Transporte |
|   Atores   | TGIF (principal) & Transportadora (secundário) | 
|   Sumário   | Início do processo de entrega por parte da LOJA e da Transportadora. |
|   Complexidade   | Alta |
|   Regras de Negócio   | RN1, RN3 & RN5 |
|   Pré-condições   | Pagamento validado |
|   Pós-condições   | Disponibilidade de Estoque & Entrega pela Transportadora |
|   Pontos de Inclusão   | Não há |
|   Pontos de Extensão  | Não há |

# Fluxo Principal
| Ações do Ator | Ações do Sistema |
| ------------- | ---------------- | 
| 1. TGIF recebe os dados do pedido              | 2. Confirma o pagamento dos produtos, solicita o transporte
|               | 3. Compartilha dados do pedido com a loja e a transportadora 
|               | 4. Valida o método de transporte escolhido.
| 5. Entra em contato com a loja para verificar estoque              | 6. Solicita confirmação de disponibilidade do estoque 
| 7. A TGIF recebe o feedback sobre o estoque da loja              | 8. Atualiza os dados do estoque
|               | 9. Solicita a separação do produto
| 10. A TGIF entra em contato com a transportadora terceirizada para checar disponibilidade, escolhida pelo cliente              | 11. Solicita a coleta do pedido
|               | 12. Tem o retorno da transportadora sobre o processo de entrega do pedido.
| 13. Confirma a entrega               | 14. O cliente recebe o feedback de que o pedido foi entregue.

# Fluxos Alternativos
### Etapa 6 - Fora de Estoque
| Ações do Ator | Ações do Sistema |
| ------------- | ---------------- |
| 6. A loja avisa sobre o produto estar fora de estoque              | 7. O Sistema cancela o pedido do cliente                  |
|               | 8. A TGIF entra em contato com o cliente e o avisa sobre o problema com estoque                 |
|               | 9. O cliente pode tentar realizar a compra em outra loja na TGIF... |               

### Etapa 10 - Problemas por parte da Transportadora Terceirizada
| Ações do Ator | Ações do Sistema |
| ------------- | ---------------- |
|               | 10. Entra em contato com o cliente e avisa que a transportadora escolhida está impossibilitada de realizar o serviço
|               | 11. Envia ao cliente outras opções de transporte
|               | 12. Cliente aciona outra transportadora
| 13. TGIF entra em contato com a outra Transportadora               | 14. Caso aprovado, solicita coleta do pedido.|               

### Etapa 12 - Ausência do cliente ao entregar o pedido
| Ações do Ator | Ações do Sistema |
| ------------- | ---------------- |
|               | 12. Entra em contato com o cliente e comunica que o produto não pode ser entregue devido sua ausência|               
| 13. A TGIF entra em contato com a transportadora sobre a nova data de entrega do pedido               | 14. A transportadora confirma a nova data de entrega com o sistema              
|               | 15. Um informe chega ao cliente sobre a nova previsão de entrega |
