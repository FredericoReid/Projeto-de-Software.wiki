A terceira fase do projeto como um todo consistiu na implementação de um diagrama de classes, com base em tudo que vimos e fizemos nas etapas anteriores.

Começamos esta etapa pontuando e colocando todos as possíveis classes do sistema, considerando todos substantivos que poderiam haver no problema e no nosso próprio caso de uso, após isto tiramos as classes não relevantes e redundantes e sobraram apenas as essenciais para o funcionamento do sistema.

Para a fase de protótipo do projeto definimos o seguinte diagrama como o mais correto: [Diagrama de Classes](https://imgur.com/a/sLf87ZX) e também elaboramos um dicionario explicando cada classes individualmente,sendo Pedido a principal.:

Endereço - A classe endereço possui todas informações relevantes em relação à onde o cliente
quer receber seu pedido. Há 3 atributos nela: Rua do tipo string, número do tipo int e
complemento do tipo string

Cliente – A classe Cliente possui 2 atributos: Endereço que é Arraylist de endereço e telefone
que é do tipo int.

Franquia - A classe Franquia possuia apenas 1 atributo, mas é muito necessária para saber por qual loja o pedido irá sair, seu atributo é GerenciaPedido do tipo boolean

Motoboy – A classe possui 2 atributos e é responsável pela entrega do pedido: O primeiro
atributo é o Nome que é do tipo string e o outro atributo é Placa do tipo string.

Atendente - A classe possui 2 atributos e é responsável pelos atendimentos via celular e
acompanhamento do pedido: O primeiro atributo é o Nome que é do tipo string e o outro
atributo é Telefone do tipo int.

Itens - A classe possui 4 atributos: Produto do tipo string e Quantidade do tipo int, Tamanho do
tipo string e Sabores também do tipo string.

Pizzaiolo - A classe é responsável pela fabricação do pedido, possui 1 atributo e 1 ação: Nome
do tipo string e PrepararPedido do tipo boolean.

Categoria - A Classe categoria é a responsável por dizer se o que esta sendo selecionado é
sobremesa, bebida ou pizza , ela possui apenas 1 atributo, que é o Tipo do tipo string.

Pedido – Esta classe por ser a mais importante possui um total de 11 atributos, é a classe que
compõe todas as especificações sobre o pedido realizado pelo cliente: Cliente do tipo string,
Código do tipo int, status do tipo string, FormPagamento do tipo string, Motoboy do tipo
string, Atendente do tipo string, Endereço do tipo string, preço do tipo double, Produto que é
um Arraylist de Itens, NotaFiscal do tipo string e Sabor do tipo string.

