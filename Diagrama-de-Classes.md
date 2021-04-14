## Diagrama de classes e dicionario de classes apresentado por: Beatriz Duque, João Pedro, Daniel Faia, Marcos Paulo e Felipe Pereira Pinho


***
![](https://github.com/biaduque/RapFarma/blob/master/5.%20Diagrama%20de%20Classes/Diagrama%20de%20classes%20sem%20opera%C3%A7%C3%B5es.png)

***
## Diagrama de classes com métodos
![](https://github.com/biaduque/RapFarma/blob/master/5.%20Diagrama%20de%20Classes/Diagrama%20de%20classes%20atualizado%201.0.png)

***
## Dicionário de dados

***
| Classe | Descrição |
|--------|-----------|
|Cliente|Classe Cliente que engloba os atributos de cada cliente, bem como os pedidos que pode realizar|
|pedido|envolve os produtos selecionados e o cliente que fez o pedido|
|pagamento|envolve os tipos de pagamentos disponíveis, tanto para o cliente (que paga) quanto para o Entregador ou Farmacia (recebem) |
|Entregador|Classe Entregador que engloba os atributos do entregador, bem como os pedidos que selecionar para entrega|
|Produto|Classe Produto que engloba o preço, quantidade, id e caracteristicas gerais do produto. Os produtos cadastrados pela farmacia são disponibilizados no catalogo da farmacia |
|catalogo|Catalogo onde estao disponiveis os produtos da farmacia |
|Farmacia|Classe Farmacia que engloba as caracteristicas da empresa, bem como seu catalogo disponivel e o pedido que ela selecionará para vender|
