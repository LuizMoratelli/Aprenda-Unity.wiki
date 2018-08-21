### **Configurando o Sprite Renderer**
`Sprite` define a imagem. <br />
`Color` define a mesclagem de cor. Padrão: branco. <br />
`Flip` define se a imagem está invertida em algum eixo. <br />
`Material` define o material. <br />
`Draw Mode` define o modo de desenho:
* `Simple` exibição padrão. Utilização: personagens, itens;
* `Sliced` exibição parcial. Utilização: HUD;
* `Tiled` exibição repetida. Utilização: background, chão.
  * `Continuous` repete a imagem n vezes;
  * `Adaptive` ajusta a imagem para ficar semelhante à original.

`Sorting Layer` define a camada de renderização. A mais abaixo prevalece, prevalece a `Order in Layer`.<br />
`Order in Layer` define a ordem de renderização em relação a camada. O valor maior prevalece<br />
`Mask Interaction` define se um objeto é visível dentro ou fora da máscara.

***

### **Manipulando o componente**
```c#
// É obrigatório inicializar esse componente para manipulá-lo
private SpriteRenderer spriteRenderer;
public Color[] corSprite;
public Material materialSprite;

void Start () {
    // Captura o componente desejado
    spriteRenderer = GetComponent<SpriteRenderer>();

    // Define a cor para uma pré-definida
    spriteRenderer.color = Color.blue;
    // Define a cor para uma cor específica (R, G, B, A)
    spriteRenderer.color = new Color(255, 255, 0, 1);
    // Define a cor para uma cor escolhida no inspector
    spriteRenderer.color = corSprite[0];

    // Define a propriedade flipX
    spriteRenderer.flipX = true;

    // Define o material
    spriteRenderer.material = materialSprite;

    // Define o Draw Mode
    spriteRenderer.drawMode = SpriteDrawMode.Tiled;

    // Define a Sorting Layer
    spriteRenderer.sortingLayerName = "frente";

    // Define o Order in Layer
    spriteRenderer.sortingOrder = 10;

    // Define a Mask Interaction 
    spriteRenderer.maskInteraction = SpriteMaskInteraction.VisibleInsideMask;

    // Desativa o componente
    spriteRenderer.enabled = false;
}
```

***

### **Invertendo personagem 2D**
Maneiras:
1. Incrementando 180 graus na posição desejada. Problema: fará com que a luz não funcione corretamente, devido a "normal";
2. Efetuando o flip do componente "Sprite Render". Problema: quando utiliza-se itens como armas;
3. Multiplicando -1 na escala da posição desejada.

***
