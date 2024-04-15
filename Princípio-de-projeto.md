# Princípio Aberto-Fechado (OCP)

É possível ver o princípio aberto-fechado em ação na implementação da interface ListFactory e suas diferentes implementações, como 
ShoppingListFactory. Esta abordagem permite estender o comportamento do sistema sem modificar o código existente.

![1](https://github.com/SamuelAugusto633/shopping/assets/118021510/b3445dbb-4504-4276-b1cc-b7e1fe951573)
![2](https://github.com/SamuelAugusto633/shopping/assets/118021510/4951ee97-4d2f-465c-9fba-5718b25a1408)


Se você quiser adicionar um novo tipo de lista, basta criar uma nova classe que implemente ListSubject e ListFactory, sem precisar modificar a classe existente.

# Princípio da Inversão de Dependência (DIP):


A dependência entre as classes é invertida por meio do uso de interfaces. Por exemplo, a classe ShoppingApp depende da interface ListObserver, não de uma implementação concreta. Isso permite que diferentes tipos de observadores possam ser utilizados sem alterar o código da ShoppingApp. 

![1](https://github.com/SamuelAugusto633/shopping/assets/118021510/a58ace19-d902-4f19-9585-2158612ea836)
![2](https://github.com/SamuelAugusto633/shopping/assets/118021510/32368b74-3058-4984-9c9e-bdec0212f787)



A classe ShoppingApp implementa o método updateList da interface ListObserver, estabelecendo uma dependência com a abstração ListObserver, não com uma implementação concreta.


# Princípio da Responsabilidade Única (SRP)


Um exemplo desse princípio pode ser encontrado na classe ShoppingList, que é responsável por gerenciar uma lista de compras. Ela contém métodos para adicionar produtos, obter a lista de produtos, salvar e carregar listas. 

![1 resumo](https://github.com/SamuelAugusto633/shopping/assets/118021510/bfb42ab3-836b-45f4-a8e3-5fded669c4ae)
![2](https://github.com/SamuelAugusto633/shopping/assets/118021510/3affb447-7f18-4b2b-9122-3868c0e81a7e)

 


Cada método da classe tem uma responsabilidade específica e bem definida, seguindo o princípio da responsabilidade única.


# Princípio da Segregação de Interfaces (ISP)


O princípio da segregação de interfaces é observado quando interfaces são segregadas em interfaces menores e mais específicas, no código, você pode ver isso na definição das interfaces ListObserver e ListFactory.

Cada uma dessas interfaces representa um papel específico no sistema: ListObserver é responsável pela observação de listas, enquanto ListFactory é responsável pela criação de listas. Isso permite que diferentes partes do sistema usem apenas as interfaces que são relevantes para elas, evitando assim a dependência de funcionalidades não utilizadas.


![1](https://github.com/SamuelAugusto633/shopping/assets/118021510/4d964d98-1d94-4f8c-a12b-06c372fe3bfe)
![2](https://github.com/SamuelAugusto633/shopping/assets/118021510/d3ba4881-4b90-474c-bc72-99a185aca0c1)


Cada interface tem um propósito claro e específico, seguindo o princípio da segregação de interfaces.

# Princípio da Substituição de Liskov (LSP)


O princípio da substituição de Liskov é respeitado quando subclasses podem ser substituídas por suas classes base sem afetar o comportamento esperado do programa. da para observar isso na relação entre a interface ListSubject e sua implementação ShoppingList.

Por exemplo, em qualquer lugar onde um objeto do tipo ListSubject é esperado, você pode substituí-lo por uma instância de ShoppingList sem alterar o comportamento do programa. Isso é possível porque ShoppingList é uma subclasse de ListSubject e, portanto, segue o contrato definido pela interface.

![Sem título](https://github.com/SamuelAugusto633/shopping/assets/118021510/2442e81c-30d2-4e7a-8aa2-2f563f150062)

Neste trecho, a lista é removida da lista de lists, que é uma lista de ListSubject. Como ShoppingList é uma subclasse de ListSubject, ela pode ser usada no lugar de ListSubject, seguindo o Princípio da Substituição de Liskov. Assim, o método deleteList pode manipular qualquer tipo de lista que seja uma subclasse de ListSubject sem alterar o comportamento do método. Isso ajuda a garantir a flexibilidade e a extensibilidade do código.

![2](https://github.com/SamuelAugusto633/shopping/assets/118021510/cf523ca0-a374-4d9a-a8a2-5d1576055d38)


Este princípio afirma que os objetos de um programa devem ser substituíveis por instâncias de suas subtipos sem afetar a funcionamento do programa. No código, você pode ver isso em ação quando as subclasses são usadas em vez de suas classes base sem causar problemas de funcionamento.

Por exemplo:
ShoppingList é uma subclasse de ListSubject, e é usada onde ListSubject é esperada sem afetar a funcionalidade do programa.



