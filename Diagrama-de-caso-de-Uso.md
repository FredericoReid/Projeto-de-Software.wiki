A segunda parte do projeto, após as analises iniciais se tratava de fazer um diagrama de caso de uso da Pizza Delivery implementando seus atores principais dentro do cenário e suas respectivas funções para que o cenário ocorresse como era esperado. 

Primeiramente, selecionamos todos os possíveis candidatos a atores e funções dentro do sistema, e após diversas mudanças e melhorias para tirar redundâncias e deixar menos decomposto seguimos no seguinte diagrama: [Diagrama de Caso de Uso Pizza Delivery](https://imgur.com/a/UUoEq5i).
 
O diagrama acima possui um dicionário com explicações básicas e objetivas de cada ator dentro do sistema para que o cenário ocorra: 

O cliente e a Atendente no caso de uso possuem o mesmo papel, então, apesar de atores diferentes eles acabam virando um único ator , o “Usuário” , que tem todas funções dentre buscar pedido, buscar produto, realizar pedido , alterar pedido ou cancelar.

A franquia tem a função de ser acionada a mais próxima quando o usuário realizar o pedido.

O gerente tem a função de cuidar da parte administrativa do negocio, ele cadastra produtos novos, realiza a manutenção da franquia e do cardápio.

O Pizzaiolo tem a função de preparar o pedido e de entregar ao motoboy.

O motoboy tem a função de entregar o pedido e receber o pagamento do cliente.

A etapa que sucede está é a detalhação mais afundo dos passos: realizar pedido, entregar pedido e acompanhar pedido.