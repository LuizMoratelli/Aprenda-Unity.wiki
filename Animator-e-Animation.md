### **Animator**
* `Avatar` serve para projetos em 3D, que indica o tipo, por exemplo humanoide.
* `Controller` define qual `Animator Controller` gerencia as animações do `GameObject`.

***

### **Criando e usando uma animação**
1. Adicionar o componente `Animator` no `GameObject` desejado.
2. Criar um `Animator Controller` no projeto.
3. Abrir a tela de `Animation`, `Window` >> `Animation` >> `Animation`.
4. Criar um novo clipe.
5. Incluir os Sprites desejados para a animação e definir o `Samples`, quantidades de quadros por segundo da animação.

### **Transição entre as Animações**
1. Desmarcar a opção `Has Exit Time` (caso a animação possa ser trocada antes de terminar, + pulo, - dano)
2. Zerar o valor `Transition Duration` para que não haja tempo de transição entre as animações.

![](https://i.imgur.com/elpDhAu.png)

### **Usando Any State**
Ao realizar uma transição de `any state` para alguma outra animação é imprescindível a necessidade de desmarcar a opção `Can Transition To Self`. Para garantir que a animação não ficará em looping.

### **Blend Tree**
Uma árvore de animações deve ser utilizada para conter um conjunto de animações, por exemplo pular e cair, que são ativadas por um criterio inicial igual, não estar colidindo com o chão, e que tem um criterio de diferença, no caso a velocaidade em Y.