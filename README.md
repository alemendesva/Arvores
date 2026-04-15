# Arvores🌳 Implementação de Árvore n-ária Randômica
Este projeto, desenvolvido para a disciplina de Algoritmos e Estrutura de Dados, explora uma estrutura de árvore personalizada onde cada nó pode possuir até 5 filhos. Diferente de uma Árvore Binária de Busca tradicional, a organização aqui é determinada por um algoritmo de sorteio aleatório.

🧐 Análise do Código
Seu código apresenta algumas características únicas que valem destacar:

Estrutura do Nó: A classe No define cinco campos distintos para filhos (filho1 a filho5) e um valor inteiro. Isso a caracteriza como uma árvore de grau 5.

Lógica de Inserção por Sorteio: O método inserir utiliza um gerador de números aleatórios (Math.random()) para decidir em qual dos 5 ramos o novo número será armazenado. Isso significa que a árvore não possui uma ordem de busca (como "menores à esquerda"), mas cresce de forma probabilística.

Recursividade: O projeto faz uso intensivo de recursão tanto para inserir elementos quanto para imprimir a estrutura hierárquica no console, utilizando identação visual para representar os níveis.

Ponto de Atenção (Desempenho): No arquivo Principal.java, o loop tenta inserir 100 milhões de elementos. Como a árvore cresce de forma aleatória e profunda, isso provavelmente causará um erro de StackOverflowError em sistemas padrão, já que cada inserção cria uma nova camada na pilha de execução da recursão.

📖 O que este projeto representa no aprendizado
Como você perguntou sobre o que colocar no README, aqui está uma sugestão de como descrever sua evolução com este código:

Objetivos Alcançados:

Manipulação de Referências: Entendimento prático de como objetos Java apontam para outros objetos para formar estruturas complexas.

Visualização de Hierarquia: Implementação de um algoritmo de percurso que utiliza "indentação" para tornar visível a profundidade dos nós.

Exploração de Árvores Não-Binárias: Saindo do padrão binário para entender como múltiplas ramificações alteram a estrutura do dado.

🛠️ Tecnologias e Estrutura

Linguagem: Java 17.

Estrutura: * No.java: Define a unidade básica da árvore.

Arvore.java: Contém a lógica de inserção randômica e impressão.

Principal.java: Classe de execução com teste de carga.

Uma dica de "amigo" para o seu código:
Na classe Principal.java, inserir 100.000.000 de itens em uma estrutura recursiva é um teste de estresse muito agressivo! Para testar se a árvore está imprimindo corretamente, tente primeiro com um número menor, como 20 ou 50, para conseguir ver o desenho das ramificações no terminal sem travar o sistema.
