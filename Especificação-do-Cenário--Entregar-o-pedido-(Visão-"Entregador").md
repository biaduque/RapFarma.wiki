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
![](https://raw.githubusercontent.com/biaduque/RapFarma/master/Especifica%C3%A7%C3%B5es/Especifica%C3%A7%C3%A3o%20-%20Entregador.png)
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
Caso de Uso EFETUAR COLETAR PEDIDO/ENTREGAR
</br>
<a data-flickr-embed="true" href="https://www.flickr.com/photos/147494408@N05/50379478833/in/dateposted-public/" title="Casos de uso Isolados - Entregador"><img src="https://live.staticflickr.com/65535/50379478833_d741b12549_c.jpg" width="800" height="511" alt="Casos de uso Isolados - Entregador"></a>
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
|3. Ator realiza o login no aplicativo com e-mail e senha|4. Sistema busca pelo login realizado <br/>5. Ator é informado que há pedidos em farmácias próximas a ele para serem entregues <br/>6. Sistema mostra quais pedidos estão disponíveis para serem retirados.|
|7. Ator seleciona Farmácia onde retirará os produtos|8. Sistema informa a qual farmácia se dirigir.|
|9. Ator retira o pedido na farmácia.|10. Sistema informa ao cliente que o pedido está a caminho.|
|11. Ator atualiza o estado da entrega|12. Sistema declara pedido como finalizado e paga o entregador.|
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