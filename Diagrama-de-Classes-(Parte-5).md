A terceira fase do projeto como um todo consistiu na implementação de um diagrama de classes, com base em tudo que vimos e fizemos nas etapas anteriores.

Começamos esta etapa pontuando e colocando todos as possíveis classes do sistema, considerando todos substantivos que poderiam haver no problema e no nosso próprio caso de uso, após isto tiramos as classes não relevantes e redundantes e sobraram apenas as essenciais para o funcionamento do sistema.

Para a fase de protótipo do projeto definimos o seguinte diagrama como o mais correto: [Diagrama de Classes](https://imgur.com/a/JXCIXDE) e também elaboramos um dicionario explicando cada classes individualmente,sendo Pedido a principal.:

Endereço - A classe endereço possui todas informações relevantes em relação à onde o cliente
quer receber seu pedido. Há 3 atributos nela: Rua do tipo string, número do tipo int e
complemento do tipo string. Ela é atribuída diretamente à usuário e à pedido, permitindo assim que seja especificado corretamente quantos endereços são possíveis.

Usuário – A classe Usuário possui 3 atributos: Endereço que é Array list de endereço, telefone
que é do tipo int e Nome do tipo String. Esta classe engloba os atendimentos via telefone (pela atendente) e
acompanhamento do pedido (que pode ser feito tanto pela atendente quanto pelo usuário)

Franquia - A classe Franquia possuía apenas 2 atributo, mas é muito necessária para saber por qual loja o pedido irá sair, seu atributo é GerenciaPedido do tipo boolean, e também tem a função de rastrear o pedido para acesso simultâneo do usuário.

Entregador – A classe possui 2 atributos e é responsável pela entrega do pedido: O primeiro
atributo é o Nome que é do tipo string e o outro atributo é CPF do tipo Int.

Item - A classe possui 5 atributos: Produto do tipo string e Quantidade do tipo int, Tamanho do
tipo string, Sabores também do tipo string e numero de sabores (servindo como apoio ao escolher os sabores de uma mesma pizza) do tipo Int.

Categoria - A Classe categoria é a responsável por dizer se o que esta sendo selecionado é
sobremesa, bebida ou pizza , ela possui apenas 1 atributo, que é o Tipo do tipo string. É importante lembrar que esta classe não existe sem o apoio da Classe Item, desta forma, ela é ligada por meio de uma composição.

Pedido – Esta classe por ser a mais importante possui um total de 9 atributos, é a classe que
compõe todas as especificações sobre o pedido realizado pelo cliente: Cliente do tipo string,
Código do tipo int, status do tipo string, FormPagamento do tipo string, Motoboy do tipo
string, Atendente do tipo string, preço do tipo double, Produto que é
um Arraylist de Itens e NotaFiscal do tipo string.

