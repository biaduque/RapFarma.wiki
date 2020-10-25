# Especificação do Cenário de Uso
<br> 

_Feito por: Daniel Faia - 31932029_

</br>
 
## Ator: Cliente 
***
Especificação do Cenário – Realizar Venda 
Especificação do cenário realizar venda envolvendo os três atores: Farmácia, cliente e entregador.
<a data-flickr-embed="true" href="https://www.flickr.com/photos/147494408@N05/50380358022/in/dateposted-public/" title="Especificação do cenário"><img src="https://live.staticflickr.com/65535/50380358022_d392b2676a_b.jpg" width="1024" height="668" alt="Especificação do cenário">

*
## Especificação ator Cliente - Interação com o sistema
![](https://raw.githubusercontent.com/biaduque/RapFarma/master/Especifica%C3%A7%C3%B5es/Especifica%C3%A7%C3%A3o%20-%20Cliente.png)
*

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

Diagrama de Casos de Uso 
Caso de Uso EFETUAR COMPRA/REALIZAR PEDIDO
<a data-flickr-embed="true" href="https://www.flickr.com/photos/147494408@N05/50380358052/in/dateposted-public/" title="Casos de uso Isolados - Usuário"><img src="https://live.staticflickr.com/65535/50380358052_cf6b3b707a_c.jpg" width="800" height="511" alt="Casos de uso Isolados - Usuário"></a>

## Especificação do cenário de Uso- Visão -> Cliente
## Identificador RF003
***
Caso de Efetuar Compra/Realizar Pedido  Visão Cliente
| Nome| Coletar pedido|
|--------|-----------|
|Ator|Cliente|
|Sumário|Realiza o pedido de um produto desejado no aplicativo. |
|Complexidade|Média|
|Regras de negócio|RN1, RN2, RN5.|
|Pré-condições|Realizar o cadastro/login.|
|Pós-condições|Receber o produto que foi pedido.|
|Pontos de inclusão|Catálogos, registrar pedidos dos produtos.|
|Pontos de extensão|Selecionar forma de pagamento.|
***
Fluxo Principal
|Ações do ator| Ações do sistema|
|--------|-----------|
|1. Ator realiza o cadastro no aplicativo com seus dados pessoais.|2. Sistema registra o cadastro no banco de dados.|
|3. Ator realiza o login no aplicativo com e-mail e senha.|4. Sistema busca pelo login realizado.|
|5. Ator seleciona os produtos que deseja comprar do catálogo.|6. Sistema informa todos os produtos que estão no carrinho.|
|7. Ator seleciona a opção de finalizar pedido.|8. Sistema informa as opções de pagamento disponíveis.|
|9. Ator seleciona a opção de pagamento de sua preferência.|10. Sistema abre campos para preencher com os dados da forma de pagamento escolhida.|
|11. Ator finaliza a compra.|12. Sistema confirma a finalização da compra.|
|--------------------------|13. Sistema informa que o produto está sendo separado para entrega.|
|--------------------------|14. Sistema informa que o pedido saiu para a entrega.|
|15. Ator recebe o produto|16. Sistema dá baixa no pedido e informa que o pedido foi finalizado.|
***
Fluxos Alternativos<br/>
Fluxo alternativo passo 1: Cadastro.
|Ações do ator| Ações do sistema|
|--------|-----------|
|1. Ator abriu o aplicativo, mas não está cadastrado.|2. Sistema informa ao usuário que se deve realizar o cadastro.|
***
Fluxo alternativo passo 11: Confirmação de pagamento.
|Ações do ator| Ações do sistema|
|--------|-----------|
|11. Ator finaliza a compra.|12. Sistema informa ao cliente que sua forma de pagamento não foi aceita.|
|--------|13. Sistema cancela o pedido.|
***
## Identificador RF001

![](https://raw.githubusercontent.com/biaduque/RapFarma/master/cliente/caso%20cliente.png)
***
![](https://raw.githubusercontent.com/biaduque/RapFarma/master/cliente/fluxo%20principal.png)
***
![](https://raw.githubusercontent.com/biaduque/RapFarma/master/cliente/fluxo%20secundario.png)



