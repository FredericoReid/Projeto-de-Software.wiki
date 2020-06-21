Aqui inciamos o processo de finalização do Projeto Pizza Express.
Mostramos seu diagrama final ([Sequencial](https://imgur.com/a/RBgah1k)) que representa sequencialmente as ações a serem tomadas pelos atores do sistema para realização de determinado processo, que neste caso é a realização da entrega do pedido.
Também incluímos um novo diagrama de [Classe](https://imgur.com/a/Ti9AFTA), só que agora de momentos específicos (neste caso, a entrega) para podermos analisar como funciona o relacionamento entre as classes representadas no diagrama sequencial

1: Entregador informa à fronteira a sua disponibilidade 

2: Fronteira passa informação à controller

3: Controller passa informação à franquia

4: Franquia passa informação à pedido

5: Pedido responde com Nº de pedido e região de entrega à controller

6: Crontroller passa resposta à fronteira

7: Fronteira passa resposta de pedido ao entregador

8: Entregador confirma a entrega de pedido

9: Confirmação passa de fronteira para controller 

10: Controller passa informação o cliente

11: Entregador inicia realização da entrega

12: Fronteira passa informação de fronteira  com localização e nome do entregado à controller

13: De controller a informação passa à Franquia

14: De franquia passa-se para cliente

15: Entregador solicita pagamento

16: Fronteira passa informação à Controller

17: De controller passa-se a informação à cliente

18: Cliente responde com a forma de pagamento

19: Informação de forma de pagamento passa de controller para fronteira

20: De fronteira passa-se a informação para o Entregador

21: O entregador confirma o pagamento 

22: Fronteira passa informação à controller

23: De controller passa-se a informação à franquia