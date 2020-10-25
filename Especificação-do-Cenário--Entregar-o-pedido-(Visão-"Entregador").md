# Especificação do Cenário de Uso 
<br> 

_Feito por: João Pedro - 31954162_

</br>

## Ator: Entregador
***
Especificação do Cenário – Realizar Venda 
Especificação do cenário realizar venda envolvendo os três atores: Farmácia, cliente e entregador.
<a data-flickr-embed="true" href="https://www.flickr.com/photos/147494408@N05/50380358022/in/dateposted-public/" title="Especificação do cenário"><img src="https://live.staticflickr.com/65535/50380358022_d392b2676a_b.jpg" width="1024" height="668" alt="Especificação do cenário">
*
## Especificação ator ENTREGADOR - Interação com o sistema
![](https://raw.githubusercontent.com/biaduque/RapFarma/master/especifica%C3%A7%C3%A3o%20do%20entregador.png)
*
***
Regras de Negócio – Casos de Uso 

***
![](https://raw.githubusercontent.com/biaduque/RapFarma/master/regras%20de%20negocio.png)
***

Diagrama de Casos de Uso 
Caso de Uso EFETUAR COLETAR PEDIDO/ENTREGAR
</br>
<a data-flickr-embed="true" href="https://www.flickr.com/photos/147494408@N05/50379478833/in/dateposted-public/" title="Casos de uso Isolados - Entregador"><img src="https://live.staticflickr.com/65535/50379478833_d741b12549_c.jpg" width="800" height="511" alt="Casos de uso Isolados - Entregador"></a>
## Especificação do cenário de Uso- Visão -> Entregador
## Identificador RF003
***
| Nome| Coletar pedido|
|--------|-----------|
|Cliente|Classe Cliente que engloba os atributos de cada cliente, bem como os pedidos que pode realizar|
|pedido|envolve os produtos selecionados e o cliente que fez o pedido|
|pagamento|envolve os tipos de pagamentos disponiveis |
|Entregador|Classe Entregador que engloba os atributos do entregador, bem como os pedidos que selecionar para entrega|
|Produto|Classe Produto que engloba o preço, quantidade, id e caracteristicas gerais do produto. Os produtos cadastrados pela farmacia são disponibilizados no catalogo da farmacia |
|catalogo|Catalogo onde estao disponiveis os produtos da farmacia |
|Farmacia|Classe Farmacia que engloba as caracteristicas da empresa, bem como seu catalogo disponivel e o pedido que ela selecionará para vender|
***
![](https://raw.githubusercontent.com/biaduque/RapFarma/master/entregador/fluxos%20principais.png)
***
![](https://raw.githubusercontent.com/biaduque/RapFarma/master/entregador/fluxo%20secundario.png)