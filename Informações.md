***
## Quem Somos 

A "Thank God It's Friday" surge com a proposta de mediar negociações entre pessoas físicas e/ou jurídicas.

A empresa trata-se de um e-commerce que oferece soluções para que pessoas e empresas possam comprar, vender, pagar e anunciar produtos por meio da internet, tendo seu envio totalmente seguro e garantido por nós dentro de território nacional.

***

## Cenário
O cenário de negócio possui um mercado altamente aquecido tendo o “Mercado Livre” como precursor dessa ideia em que nos baseamos, ligado diretamente com o e-commerce em território nacional e entregas realizadas com o auxílio de empresas privadas (como por exemplo Loggi, Uber, Rappi). 

O contraponto existente nessa situação seria a ampla concorrência de empresas que já estão consolidadas, o próprio Mercado Livre por exemplo, e as que estão surgindo, como por exemplo a Shopee.

***

## Fronteiras
Uma das fronteiras sem dúvidas seria a econômica, em questões de como começar a desenvolver, como adquirir a confiança de pessoas a investir em nossa empresa, como contatar empresas de transporte confiáveis e com um bom negócio para ambas as partes; além disso, temos também as questões regionais, como a TGIF se trata de uma empresa que atuará em território nacional, necessitamos da extensão territorial e precisamos aprender a nos moldar de acordo com os costumes regionais, já que esses são fatores que determinam o sucesso ou fracasso de um negócio em determinadas regiões do país.

Nossa empresa contará com a colaboração de empresas privadas de transporte para maior segurança e controle dos produtos, e também com a participação de pessoas físicas e jurídicas realizando transações de diversos produtos.
 
***

## Atividades de negócio
* Empresa (TGIF): Logística, Lojas.
* Loja: Vendedores, Produtos.
* Transportadoras Privadas: Recebimento e envio de produtos.
* Cliente: Compra, recebimento de produtos. 

***
## Fluxograma de atividades

![](https://i.imgur.com/pG7WbdA.png)

***
# Diagrama Casos de Uso

![](https://i.imgur.com/DKRjQQo.png)

***
## Dicionário do Fluxo de Casos de Uso

### Atores do Projeto
* **Cliente**:
Realiza o cadastro na TGIF, pesquisa na plataforma o produto que deseja, seleciona a loja que tem o produto desejado, seleciona o metodo de entrega por meio dessa loja, coloca suas informações para entrega, realiza o pagamento do produto, recebe o status e processo do seu pedido, recebe o produto que comprou.

* **TGIF**:
Age como um mediador entre transações e relações Cliente-Loja-Transportadora. Recebe informações do Cliente & Lojas, acompanha e retorna dados dos pedidos, calcula o frente a partir das transportadoras disponíveis em cada loja, valida os pagamentos feito pelos clientes, envia status dos pedidos para os clientes e para as lojas, confirma a entrega dos pedidos e por fim, recebe o feedback dos participantes (clientes, lojas, transportadoras).

* **Loja**:
Atualiza a disponibilidade dos produtos em estoque, atende clientes necessitados, recebe dados de pedidos... Caso tudo esteja de acordo, a loja escolhida pelo cliente, irá embalar o produto e entregar nas mãos da transportadora escolhida pelo cliente, em seguida contatando a nossa empresa TGIF para que possamos continuar o atendimento ao cliente.

* **Transportadora**:
Recebe os dados do pedido realizado pelo cliente e confirmados pela loja e a TGIF, realiza o envio do produto, retorna o status do pedido (caso tenha sido entregue ou não, e o porque)

## Casos de Uso
* **Realiza Pedido**:
Através da pesquisa do cliente e sua vontade, ele escolhe o que deseja comprar, a opção de envio (frete) e realiza o pedido (efetua pagamento)

* **Valida o Pedido**:
A TGIF irá agir como mediador e validar o pagamento do Cliente, assim então retornando o status da ordem tanto para o cliente como para a loja

* **Checa a logística e estoque**:
A TGIF irá checar o estoque do produto, informação disponibilizada pela loja que diz ter aquele pedido realizado pelo cliente, assim então dando continuidade ao processo.

* **Solicita o Transporte**:
A TGIF irá checar se a solicitação de transporte realizada pelo cliente é valida, e realmente está disponível naquela loja, em caso positivo, irá fornecer os dados do pedido para a loja e a transportadora. 

* **Embala o produto para Transporte**:
A loja fica responsável por embalar o produto e garantir de que chegue nas melhores condições na casa do cliente. Caso ocorram problemas, o cliente terá o direito de entrar com uma reclamação.

* **Envia o Produto**:
A transportadora recebe o pedido em seu ponto de coleta, ou até mesmo diretamente no transporte (caminhão, carro), e começa o processo para envio do produto ao cliente, agora em responsabilidade da TGIF e Transportadora.

* **Retorna que foi entregue**:
A transportadora retorna para a TGIF que o produto foi entregue com sucesso (ou não), para que então a nossa empresa possa contatar tanto a loja como o cliente sobre o status do pedido e situação de entrega (cliente estava presente ou não, por exemplo).

***

# Diagrama de Classes de Domínio
![](https://i.imgur.com/P8QYrFM.png)

## Dicionário de Dados
* **Cliente**
1. Atributos: Usuário, E-mail, CPF & Senha.
2. Funções: O cliente realiza o pedido

* **Loja**
1. Atributos: Nome, CNPJ da loja, Categoria dos Produtos & E-mail.
2. Funções: Realizar o atendimento ao cliente caso necessário, estocar os produtos e vende-los.

* **Pedido**
1. Atributos: Frete do pedido, Preço, Produto que contém no pedido, Desconto caso tenha e o Código do pedido.
2. Funções: Contém os produtos, através desta etapa é solicitado o pagamente que é realizado pelo cliente e em seguida entregue a transportadora.

* **Transação**
1. Atributos: Valor, Opções de pagamento, Parcelas (caso escolhido cartão ou PIX).
2. Funções: Solicitada após o pedido, para dar prosseguimento a transportadora.
3. Generalizações: Cartão, Boleto & Pix.

* **Transportadora**
1. Atributos: Pagamento & Entrega.
2. Funções: Entregar os pedidos e realizar o feedback ao sistema.
3. Generalizações: Outras Transportadoras Privadas, Rappi, Uber, Correio.

* **Produto**
1. Atributos: Preço & Quantidade.
2. Funções: É requisitado quando ocorre um pedido específico; fica armazenado no estoque enquanto a loja não realiza a venda.

* **Estoque**
1. Atributos: S/ Atributos.
2. Funções: Armazenar produtos.

***

# Diagrama de Sequência Inicial
## Casos de Uso

## Diagrama de Sequência: Realiza Pedido
### Elaborado por: Luan Lemos
![](https://i.imgur.com/RnSHSbt.png)

![](https://i.imgur.com/5qtiDNr.png)

## Diagrama de Sequência: Solicita Transporte
### Elaborado por: Jones Czinczel
![](https://i.imgur.com/AFckqJw.png)

![](https://i.imgur.com/jXtXB8y.png)

