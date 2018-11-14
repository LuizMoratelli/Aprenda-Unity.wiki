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