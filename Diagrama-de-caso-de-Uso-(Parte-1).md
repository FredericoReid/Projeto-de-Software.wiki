A segunda parte do projeto, após as analises iniciais se tratava de fazer um diagrama de caso de uso da Pizza Delivery implementando seus atores principais dentro do cenário e suas respectivas funções para que o cenário ocorresse como era esperado. 

Primeiramente, selecionamos todos os possíveis candidatos a atores e funções dentro do sistema, e após diversas mudanças e melhorias para tirar redundâncias e deixar menos decomposto seguimos no seguinte diagrama: [Diagrama de Caso de Uso Pizza Delivery](![Diagrama de Caso de Uso Pizza Delivery](https://imgur.com/a/lb8vtzl)).
 
O diagrama acima possui um dicionário com explicações básicas e objetivas de cada ator dentro do sistema para que o cenário ocorra: 

O cliente e a Atendente no caso de uso possuem o mesmo papel, então, apesar de atores diferentes eles acabam virando um único ator , o “Usuário” , que tem todas funções dentre: acompanhar pedido, incluir pedido , alterar pedido ou cancelar.

A franquia tem a função de incluir pedidos e ser localizada a mais próxima ao Motoboy para a realização da entrega.

O gerente tem a função de cuidar da parte administrativa do negocio, ele cadastra produtos novos, realiza a manutenção da franquia e do cardápio.

O Entregador tem a função receber um chamado da franquia mais próxima, realizar a entrega e receber o pagamento do cliente.

A etapa que sucede (Diagrama de classes) está é a detalhação mais profunda dos passos: realizar pedido, entregar pedido e acompanhar pedido.