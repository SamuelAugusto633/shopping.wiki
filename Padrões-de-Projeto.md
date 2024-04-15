# Padrão Singleton

Classe ListLoader
A classe ListLoader é responsável por carregar listas a partir de um arquivo de texto e criar instâncias correspondentes de listas de compras para serem usadas no aplicativo.

O padrão Singleton é implementado nesta classe para garantir que apenas uma instância de ListLoader seja criada e compartilhada em todo o aplicativo.

Instância Única: A classe possui uma instância estática privada da própria classe, chamada INSTANCE, que é inicializada quando a classe é carregada.

Método Estático para Acesso: Um método estático chamado getInstance() é fornecido para acessar a instância única de ListLoader. Esse método retorna a instância única existente ou cria uma nova se ainda não existir.


    O método loadLists() é responsável por ler as listas de compras de um arquivo de texto e criar instâncias correspondentes de ShoppingList.

    Retorno: Retorna um ArrayList<ListSubject> contendo as listas de compras carregadas do arquivo.

	Leitura do Arquivo: Utiliza um objeto BufferedReader para ler o conteúdo do arquivo "lists.txt" linha por linha.

	Criação de Listas de Compras: Cria instâncias de ShoppingList para cada lista encontrada no arquivo e adiciona produtos conforme necessário.

	Finalização: Retorna a lista de compras carregada após concluir a leitura do arquivo.

Essa abordagem garante que as listas de compras sejam carregadas de forma eficiente e que apenas uma instância de ListLoader seja utilizada em todo o aplicativo.

![1](https://github.com/SamuelAugusto633/shopping/assets/118021510/17c21169-5652-43b5-a3fd-2703ea218288)
![2](https://github.com/SamuelAugusto633/shopping/assets/118021510/da15ea63-5fa2-42da-8358-10d43bfb69ff)


# Padrão Observer

![1](https://github.com/SamuelAugusto633/shopping/assets/118021510/b4ab37b2-6a69-410b-95fe-569d55351edb)



    ListSubject: Esta classe representa o sujeito observado. Ela mantém uma lista de observadores (observers) que estão interessados em serem notificados 
    sobre mudanças de estado.

    attach(ListObserver observer): Este método permite que um observador seja anexado à lista de observadores do sujeito. Quando ocorrem mudanças de 
    estado, esses observadores serão notificados.

    notifyObservers(): Este método percorre a lista de observadores e chama o método updateList() de cada observador. Isso notifica todos os observadores 
    registrados sobre a ocorrência de mudanças no sujeito observado.

Essa implementação permite que objetos interessados (observadores) sejam notificados automaticamente quando o estado do sujeito observado (nesse caso, ListSubject) é alterado. Isso facilita a comunicação e a sincronização entre diferentes partes do sistema.


![2](https://github.com/SamuelAugusto633/shopping/assets/118021510/fbc254cb-4fd2-426a-8d86-76d33e176a55)

Interface ListObserver:


	ListObserver: Esta é uma interface que define o contrato para os observadores. Ela contém um único método updateList() que os observadores devem 
        implementar.

	updateList(): Este método é chamado quando o estado do sujeito observado é atualizado. Os observadores implementam este método para definir como 
        devem reagir a essas atualizações. Cada observador pode ter sua própria lógica de atualização, dependendo das necessidades específicas do 
        sistema.


Essa interface é fundamental para o padrão Observer, pois define a estrutura que os observadores devem seguir para receber notificações sobre mudanças no sujeito observado. Isso permite que diferentes tipos de observadores sejam facilmente adicionados ao sistema, fornecendo uma maneira flexível de lidar com eventos de mudança de estado.

Classe ShoppingApp 

A classe ShoppingApp é um exemplo de observador que recebe notificações quando ocorrem mudanças nas listas de compras. Ela estende a classe JFrame e implementa a interface ListObserver. Durante a inicialização, ela se registra como um observador do ListSubject relevante e implementa o método updateList para reagir às atualizações na lista de compras. Essa abordagem facilita a comunicação entre os diferentes componentes do sistema, garantindo que as partes interessadas sejam notificadas e possam responder às mudanças de forma adequada.


![3](https://github.com/SamuelAugusto633/shopping/assets/118021510/6f58e51a-3ee4-4235-a810-52d116d2aa1d)
![4](https://github.com/SamuelAugusto633/shopping/assets/118021510/98b6c408-3172-4cae-9337-fd6c824f94af)
![5](https://github.com/SamuelAugusto633/shopping/assets/118021510/2e2c0424-a6ca-476d-ae5d-bf35a384016a)


Neste trecho, podemos identificar:
1.	Implementação da Interface ListObserver: A classe ShoppingApp implementa a interface ListObserver, indicando que ela pode receber notificações de mudanças nas listas de compras.

2.	Registro como Observador: Durante a inicialização do aplicativo (ShoppingApp), a instância é registrada como observador de cada lista de compras carregada do arquivo.

3.	Método updateList(): Este método é chamado sempre que ocorrem mudanças nas listas de compras. Aqui, ele chama o método displaySelectedList(), que atualiza a interface gráfica para refletir as mudanças na lista selecionada.

Essa abordagem garante que a classe ShoppingApp seja notificada sempre que houver uma mudança nas listas de compras, permitindo que ela atualize sua interface gráfica de acordo, proporcionando uma experiência consistente ao usuário.


# Padrão Factory

Na classe ShoppingListFactory, estamos implementando o Factory Method Pattern. Este padrão é utilizado quando queremos criar objetos, mas deixamos a decisão sobre qual classe concreta instanciar para as subclasses ou implementações concretas.

1	Interface ListFactory:

	A interface ListFactory define o método createList, que é responsável por criar instâncias de ListSubject.

2	Classe ShoppingListFactory:

	A classe ShoppingListFactory implementa a interface ListFactory.
	Ela fornece uma implementação específica do método createList, que cria e retorna uma nova instância de ShoppingList.
	Dentro do método createList, estamos instanciando um objeto ShoppingList, passando o nome fornecido como argumento para o construtor.

3	Retorno de uma Instância Concreta:

	O método createList da ShoppingListFactory retorna uma instância concreta de ShoppingList.
	Este método abstrai os detalhes de criação de ShoppingList, permitindo que outros componentes do sistema solicitem a criação de listas de compras 
        sem precisar conhecer os detalhes de implementação.

4	Flexibilidade e Extensibilidade:

	O Factory Method Pattern oferece flexibilidade e extensibilidade ao permitir que diferentes implementações de ListFactory criem diferentes tipos 
        de listas (ListSubject) sem modificar o código cliente.
	Por exemplo, se quisermos adicionar um novo tipo de lista no futuro, podemos criar uma nova implementação de ListFactory específica para esse 
        tipo de lista, sem precisar alterar o código existente.

![2 que e 1](https://github.com/SamuelAugusto633/shopping/assets/118021510/0f995d12-ed73-4463-b049-dbd40b23005e)
![1](https://github.com/SamuelAugusto633/shopping/assets/118021510/3b2e6af6-288d-41c4-9514-e8e538e69d90)
![3](https://github.com/SamuelAugusto633/shopping/assets/118021510/9c7500e2-4482-4803-b7f5-906d6af1b5de)


Dessa forma, o Factory Method Pattern permite desacoplar o código que solicita a criação de objetos do código que realmente os cria, promovendo assim um design mais flexível, extensível e de fácil manutenção.


# Padrão Composite 

A classe ShoppingList exibe características semelhantes a um composto de produtos. Ela desempenha o papel de um recipiente para objetos de produto, fornecendo métodos para gerenciar e manipular essa coleção de forma coesa e consistente. Ao encapsular uma lista de produtos e fornecer métodos para adicionar, remover e acessar esses produtos, a classe ShoppingList promove o princípio da responsabilidade única e a coesão, essenciais para um design eficaz e de fácil manutenção. Além disso, ao tratar a lista de produtos como uma entidade única, a classe ShoppingList simplifica a interação com o restante do sistema, ocultando os detalhes internos de implementação dos produtos individuais. Embora não seja uma implementação explícita do padrão Composto, a classe ShoppingList compartilha muitas características semelhantes e demonstra os princípios de composição e encapsulamento, promovendo assim um design claro e modular.

![Sem título](https://github.com/SamuelAugusto633/shopping/assets/118021510/d334bab7-89c1-4efb-9c4a-afc718398369)


A semelhança da classe ShoppingList com o padrão Composite pode ser destacada nos seguintes pontos:

1	Encapsulamento de Produtos:

	Assim como no padrão Composite, onde um componente pode ser um composto de outros componentes, a ShoppingList encapsula uma lista de produtos 
        (Product).

2	Métodos para Manipulação de Produtos:

	A ShoppingList fornece métodos para adicionar produtos (addProduct), obter a lista de produtos (getProducts) e realizar outras operações 
        relacionadas à manipulação dos produtos, sem expor a complexidade interna de como essas operações são executadas. Isso é semelhante à interface 
        comum fornecida pelos componentes em um padrão Composite.

3	Comportamento Uniforme:

	A ShoppingList define uma interface comum para todas as operações de manipulação de produtos, independentemente do tipo específico de produto. 
        Isso reflete a ideia central do padrão Composite, onde os clientes interagem com todos os componentes (folhas ou compostos) de maneira uniforme, 
        sem precisar distinguir entre eles.

4	Tratamento Homogêneo de Produtos:

	Na ShoppingList, os produtos individuais são tratados de maneira homogênea, independentemente de sua complexidade ou estrutura interna. Isso 
        reflete a abordagem do padrão Composite, onde todos os componentes são tratados como "componentes" sem distinção entre folhas (produtos 
        individuais) e nós (listas de produtos).

5	Composição Recursiva:

	Embora não seja diretamente implementada na ShoppingList, a capacidade de adicionar uma ShoppingList como um produto dentro de outra ShoppingList 
        (se desejar) reflete o aspecto recursivo da composição encontrado no padrão Composite. Isso permite uma estrutura hierárquica de listas de 
        compras, onde uma lista pode conter outras listas como subgrupos de produtos.


Portanto, embora a ShoppingList não seja uma implementação direta do padrão Composite, ela exibe várias características semelhantes e compartilha os mesmos princípios subjacentes de composição e encapsulamento, promovendo assim um design modular e extensível.



# Padrão Builder 

O Builder Pattern é implementado na classe ProductBuilder. Ele fornece métodos fluídos para configurar atributos de um objeto Product antes de finalmente construí-lo. O método build cria e retorna o objeto Product com os atributos configurados.

![1](https://github.com/SamuelAugusto633/shopping/assets/118021510/d430a898-943a-4172-bb78-867397fcd328)


1	Atributos Privados: A classe ProductBuilder possui um atributo privado name, que representa o nome do produto a ser construído.

2	Métodos de Configuração: O Builder Pattern oferece métodos fluídos para configurar os atributos do objeto antes de sua construção. No caso, o 
        método setName(String name) permite definir o nome do produto e retorna uma referência para o próprio construtor. Isso permite encadear chamadas 
        de métodos para configurar diferentes atributos de forma concisa.

3	Método de Construção: O método build() é responsável por criar e retornar o objeto Product com os atributos configurados. Neste caso, ele 
        instancia um novo objeto Product com o nome definido através do método setName().

Influência no Código:

influências positivas no código:

	Legibilidade e Clareza: Permite uma configuração mais clara e legível dos atributos de um objeto Product, evitando construtores com múltiplos 
        parâmetros ou métodos de configuração separados.

	Encadeamento de Métodos: O padrão permite o encadeamento de chamadas de métodos, o que simplifica o processo de configuração do objeto e torna o 
        código mais conciso.

	Flexibilidade: Facilita a adição de novos atributos opcionais ao objeto Product no futuro, sem a necessidade de alterar a assinatura do 
        construtor ou criar construtores sobrecarregados.

	Manutenibilidade: Melhora a manutenibilidade do código, tornando mais fácil entender e modificar a lógica de construção dos objetos Product.



Em resumo, a implementação do Builder Pattern na classe ProductBuilder oferece uma maneira flexível e elegante de construir objetos Product, melhorando a legibilidade, a manutenibilidade e a flexibilidade do código.

# Padrão Command 


O Command Pattern é implementado na classe DeleteListCommand, que encapsula a ação de excluir uma lista. Ela implementa a interface ActionListener, fornecendo um objeto de comando que pode ser executado quando necessário.
Após cada trecho de código, você pode incluir uma descrição explicando como a implementação corresponde ao padrão ou princípio de projeto mencionado. Isso ajudará a ilustrar como seu código segue esses conceitos e facilitará a criação do documento.

![1](https://github.com/SamuelAugusto633/shopping/assets/118021510/21c02d04-f723-41b6-80d1-78d93c0ba094)


Funcionamento no código:

1	Implementação da Interface ActionListener:

	A classe DeleteListCommand implementa a interface ActionListener, que é fornecida pelo Swing para lidar com eventos de ação, como clicar em um 
        botão. Isso permite que o DeleteListCommand seja associado a um componente de interface do usuário (como um botão) e responda a eventos de ação.

2	Encapsulamento da Ação de Excluir Lista:

	No método actionPerformed, a lógica para excluir uma lista de compras é encapsulada. Quando o evento de ação é acionado (por exemplo, clicar em 
        um botão de exclusão de lista), o método actionPerformed é chamado, executando a ação encapsulada de exclusão da lista.

3	Objeto de Comando Executável:

	O DeleteListCommand fornece um objeto de comando que pode ser executado quando necessário. Ao associar o DeleteListCommand a um componente de 
        interface do usuário (por exemplo, um botão), ele se torna um manipulador de evento que pode ser ativado pelo usuário para executar a ação de 
        exclusão da lista.

4	Separação do Solicitante do Executor:

	No contexto do Swing, o componente de interface do usuário que aciona o evento de ação (por exemplo, um botão) é o solicitante, enquanto o 
        DeleteListCommand é o executor da ação. Essa separação permite desacoplar o componente de interface do usuário da lógica de execução da ação, 
        promovendo uma melhor organização e manutenção do código.


Portanto, a implementação do padrão Command na classe DeleteListCommand fornece uma maneira flexível e desacoplada de encapsular e executar ações específicas em resposta a eventos de interface do usuário, como a exclusão de uma lista de compras. Isso promove um design mais modular, extensível e de fácil manutenção.








