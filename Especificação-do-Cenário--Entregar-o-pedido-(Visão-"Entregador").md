# Especificação do Cenário de Uso 
<br> 

_Feito por: João Pedro - 31954162_

</br>

## Ator: Entregador
***
Especificação do Cenário – Realizar Venda 
Especificação do cenário realizar venda envolvendo os três atores: Farmácia, cliente e entregador.
![](https://raw.githubusercontent.com/biaduque/RapFarma/master/Especifica%C3%A7%C3%A3o%20do%20cen%C3%A1rio.png)
*
## Especificação ator ENTREGADOR - Interação com o sistema
![](https://github.com/biaduque/RapFarma/blob/master/Especifica%C3%A7%C3%B5es/Especifica%C3%A7%C3%B5es/Diagrama%20de%20Especifica%C3%A7%C3%A3o%20-%20Entregador.png)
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
|RN7|Os dados dos usuários devem ser criptografados e protegidos.|
|RN8|Os usuários devem aceitar os termos e condições de uso do aplicativo no momento do cadastro.|

***

Diagrama de Casos de Uso 
Caso de Uso EFETUAR COLETAR PEDIDO/ENTREGAR
<br>
![](https://github.com/biaduque/RapFarma/blob/master/Especifica%C3%A7%C3%B5es/Especifica%C3%A7%C3%B5es/uso%20entregador.png)

## Especificação do cenário de Uso- Visão -> Entregador
## Identificador RF003
***
Caso de Efetuar Compra/Realizar Pedido  Visão Entregador
| Nome| Coletar pedido|
|--------|-----------|
|Ator|Entregador|
|Sumário|Coleta o pedido, feito pelo cliente, na farmácia. |
|Complexidade|Média|
|Regras de negócio|RN3, RN6.|
|Pré-condições|Realizar o cadastro/login.|
|Pós-condições|Coletar o produto pedido.|
|Pontos de inclusão|Pontos de Inclusão	Verificar solicitações de pedidos.|
|Pontos de extensão|Pontos de Extensão	Receber pela entrega.|
***
## Fluxo Principal
|Ações do ator| Ações do sistema|
|--------|-----------|
|1. Ator realiza o cadastro no aplicativo como entregador|2. Sistema registra o cadastro no banco de dados|
|3. Ator realiza o login no aplicativo com e-mail e senha|4. Sistema busca pelo login realizado <br> 5. Sistema informa pedidos disponíveis |
|6. Ator verifica solicitações de pedidos e seleciona um para retirar|7. Sistema retorna o endereço da farmácia| Sistema mostra quais pedidos estão disponíveis para serem retirados.|
|8. Ator confirma Coleta|9. Sistema informa atualiza o status do pedido. <br> 10. Sistema informa ao cliente que o pedido está a caminho.|
|11. Ator atualiza o estado da entrega|12. Sistema declara pedido como finalizado <br> 13. Sistema libera pagamento do entregador|
***
## Fluxos Alternativos<br/>
Fluxo alternativo passo 1: cadastro
|Ações do ator| Ações do sistema|
|--------|-----------|
|1. Se o ator já possui um cadastro|2. Sistema o direciona para a página de login|
***
Fluxo alternativo passo 7: selecionando o pedido
|Ações do ator| Ações do sistema|
|--------|-----------|
|7. Ator seleciona farmácia já selecionada por outro entregador.|8. Sistema informa que já foi selecionada e cancela a solicitação|  