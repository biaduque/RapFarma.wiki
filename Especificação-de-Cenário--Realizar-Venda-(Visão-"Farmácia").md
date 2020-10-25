# Especificação do Cenário de Uso 

<br> 

_Feito por: Beatriz Duque 31906621_

</br>

## Ator:Farmácia
***
## Especificação do Cenário – Realizar Venda 
FLUXOGRAMA do cenário realizar venda envolvendo os três atores: Farmácia, cliente e entregador.
<a data-flickr-embed="true" href="https://www.flickr.com/photos/147494408@N05/50380358022/in/dateposted-public/" title="Especificação do cenário"><img src="https://live.staticflickr.com/65535/50380358022_d392b2676a_b.jpg" width="1024" height="668" alt="Especificação do cenário">

***
## Especificação ator farmácia - Interação com o sistema
![](https://raw.githubusercontent.com/biaduque/RapFarma/master/Especifica%C3%A7%C3%B5es/Especifia%C3%A7%C3%A3o%20-%20Farm%C3%A1cia.png)
***
Regras de Negócio – Casos de Uso 

***
|Número|Regra de negócio|
|--------|-----------|
|RN1|Os logins só serão aceitos após a validação do CNPJ da farmácia.|
|RN2|Os logins de usuário cliente só serão aceitos após validação e cadastro do CPF.|
|RN3|Os logins de entregadores só serão aceitos após a validação de seu CPF e cadastro como entregador.|
|RN4|As farmácias devem concordar com os impostos e taxas do aplicativo, cadastrando sua carteira virtual no mesmo.|
|RN5|Os usuários clientes efetuam o pagamento diretamente ao aplicativo e este encaminha o pagamento (descontando impostos e taxas) à farmácia.|
|RN6|Os entregadores recebem o valor da corrida diretamente da farmácia.|
***

## Diagrama de Casos de Uso 
Caso de Uso REALIZAR VENDA/SEPARAR PEDIDO
<a data-flickr-embed="true" href="https://www.flickr.com/photos/147494408@N05/50380177556/in/dateposted-public/" title="Casos de uso Isolados - Farmácia"><img src="https://live.staticflickr.com/65535/50380177556_23ef9c3631_z.jpg" width="640" height="409" alt="Casos de uso Isolados - Farmácia">
***

<br> 

## Especificação do cenário de Uso- Visão -> Farmácia
## Identificador RF002

</br>

Caso de Realizar Venda –> Visão Farmácia 

| Nome| Coletar pedido|
|-----|-----------|
|Ator|Farmácia|
|Sumário|Separa o pedido de um cliente dado aquilo que lhe foi solicitado|
|Complexidade|Alta|
|Regras de negócio|RN1, RN4,RN5,RN6|
|Pré-condições|Confirmação do pagamento do cliente |
|Pós-condições|Informar ao cliente o encaminhamento do pedido|
|Pontos de inclusão|Solicitações de pedidos|
|Pontos de extensão|Aguardar a realização do pagamento|

<br> 

## Fluxo Principal
| Ações do Ator | Ações do Sistema |
|---------------|------------------|
|1. Ator loga em seu usuário com email e senha|2. Sistema busca pelo cadastro informado|
|3. Ator atualiza/cadastra produtos em seu catálogo de produtos virtual.|4. Sistema exibe e atualiza o banco de dados separado para este ator e seu catálogo de produtos|
|5. Ator checa o recebimento de pedidos.|6. Sistema informa o pedido recebido para a fármacia |
|7. Confirma o recebimento do pedido|8. Sistema informa ao cliente que fez o pedido que este foi aprovado e está pronto para ser pago|
|9. Aguarda o pagamento |10. Sistema transfere o pagamento à carteira virtual da farmácia|
|11. Aguarda a retirada do entregador |12. Sistema informa como disponivel o produto para entregadores disponiveis|
|13. Atualiza o status do pedido|14. Sistema atualiza o status do pedido para ENCAMINHADO exibindo uma mensagem ao cliente|

## Fluxo Alternativo

</br>

Fluxo alternativo passo 1: Login
|Ações do ator| Ações do sistema|
|--------|-----------|
|1. Ator informa não possuir um login|2. Sistema o direciona para a página cadastro|
***
Fluxo alternativo passo 7: Aguarda Pagamento
|Ações do ator| Ações do sistema|
|--------|-----------|
|        |10. Sistema informa o cliente que sua forma de pagamento selecionada não foi aceita<br/>11. Sistema cancela o pedido|  