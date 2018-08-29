### **Movimentação utilizando `Tranform`**

Utilizando movimentação de objetos a partir do transform(Translate, MoveToward, Lerp, ...) nota-se diferença da distância movida dependendo da quantidade de frames que o jogo estiver sendo executado.

### **`void FixedUpdate()`**
Quando utilizado, o FPS não interfere no resultado final do movimento, pois tem uma taxa de atualização fixa.

### **`Time.deltaTime`**
Em média equivalerá à 0.16, é o tempo de variação entre 2 frames, fazendo com que não interfira na movimentação, independente do FPS. Sendo assim, sempre que for alterado algo do `Transform` de um objeto deve-se utilizar `Time.deltaTime`.

### **Movimentação utilizando Física** 

Utilizando movimentação de objetos a partir da física nota-se que não há influência dos FPS, pois é gerenciado pelo `FixedUpdate()`.