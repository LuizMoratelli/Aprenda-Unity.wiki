### **Canvas**
Quando for trabalhado com Canvas é preciso manter o Aspect Rate que será utilizado (16:9).<br />
A ordem de exibição de cada componente do Canvas é decidida de acordo com a ordem dos filhos do objeto Canvas, sendo que o mais de cima será o primeiro a ser renderizado, ficando em baixo dos demais.<br />
Pode-se excluir o EventSystem, se e somente se, não houverem quaisquer eventos no canvas (botões, sliders, etc.).<br />
Adicionando um canvas na cena. <br />
![](https://i.imgur.com/Robw9I3.png) <br />

### **Configurando o Canvas**
1. `Render Mode`
    * `Screen Space - Camera` Dessa forma o canvas se ajustará à câmera. <br />
![](https://i.imgur.com/8JM6U8q.png)

2. `UI Scale Mode` Define como será o comportamento do canvas
    * `Scale With Screen Size` dessa forma o canvas será escalado de acordo com um valor de referência <br />
![](https://i.imgur.com/vGqsg3k.png)

3. `Match` define quando a escala está certa, ao alcançar o aspect ratio em largura (0), em altura (1) ou em ambos(0.5)
4. `Sorting in Layer` o recomendado é criar uma layer para o canvas, normalmente HUD

### **Image**
É possível definir o valor de um objeto image clicando no botão `Set Native Size`.

### **Âncoras**
Através delas é possível definir qual será a base dos cálculos de posição. `Stretch` é a opção para que utilize as dimensões do objeto pai.

### **Button**
Utilizado para criar ações clicáveis no jogo.

### **Text**
Necessário utilizar a dependência `UnityEngine.UI`. <br />

### **Alterando valor do texto via script**
```C#
public Text scoreText;

scoreText.text = "Score";
```
