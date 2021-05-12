# Teste de unidade 

Os testes apresentados a seguir representam uma aplicação de rotina de testes realizados com os principais casos de uso do Software

Teste da unidade realizaPedido( ) 
![](https://github.com/biaduque/RapFarma/blob/master/5.%20Diagrama%20de%20Classes/Diagrama%20de%20classes%20atualizado%201.0.png)

|Teste de Unidade|Estado de avaliação|
|--------|-----------| 
A função deve criar um novo pedido | 
A função deve incluir o pedido na lista de pedidos | 
A função deve criar uma nova instância de dados bancários | 
A função valida o pagamento | 
A função retorna TRUE se o pagamento for válido | 
A função retorna FALSE se o pagamento for inválido | 


# Teste de sistema

## Teste de caso de uso da classe Cliente 

![](https://github.com/biaduque/RapFarma/blob/master/4.%20Especificacao/4.1%20Visao%20Cliente/Uso%20cliente.png)

|Caso de uso - Cliente realiza pedido|Situação|Estado de avaliação|
|--------|-----------|-----------|
RE3 - Quando o cliente visualiza o carrinho, pode adicionar, alterar a quantidade, remover um produto, visualizar o total ou finalizar o pedido | O cliente visualiza o carrinho com seus produtos
RF3- O sistema deve adicionar produtos no carrinho virtual | O cliente seleciona um item e o envia para o carrinho
RF4- O sistema deve somar itens e retornar um total para o cliente | O cliente visualiza o carrinho com seus produtos atualizados
RF5- O sistema deve excluir um produto do carrinho | O cliente seleciona a opção de excluir um determinado produto do carrinho
RF10- O sistema deve retornar as formas de pagamento ao usuário	| O cliente finaliza o pedido e espera o sistema disponibilizar as formas de pagamento
RF11- O sistema deve validar o pagamento | O cliente insere os dados do pagamento
RD2 - O sistema deve exibir: produto, quantidade, valor e total (no carrinho) | O cliente seleciona a opção de visualizar carrinho
RF9- O sistema deve finalizar o pedido | O cliente é notificado que o pedido foi concluído
Carrinho vazio | Cliente recebe a mensagem de carrinho vazio
