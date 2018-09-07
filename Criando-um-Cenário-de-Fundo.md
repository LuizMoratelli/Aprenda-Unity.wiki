### **Criando uma nova Layer para o Fundo**
Basta adicionar uma nova Layer, lembrando que as Layers são processadas de cima para baixo, ou seja, a que estiver mais a cima será a mais de trás do cenário e a que estiver mais abaixo será a da frente.
![](https://i.imgur.com/o8R8aPu.png)

### **Configurando o Céu**
Objeto que ficará mais atrás, funcionando com uma imagem normal.
![](https://i.imgur.com/gOqCtWr.png)

### **Configurando as Montanhas**
Objeto que ficará no meio, deve ser adicionando um Mesh Renderer e Mesh Filter.
![](https://i.imgur.com/NlsuJtP.png)
Ajustar o tamanho e posição do Mesh Renderer <br />
![](https://i.imgur.com/wVBgEH7.png) <br />
Pelo fato do Mesh Filter (Quad) ser um objeto 3D as configurações de Layer e Order in Layer serão por Script, por default ele vem na layer default. <br />
Para utilização destes componentes será necessário criar um Material, para Sprites 2D com fundo transparente pode-se utilizar o Shader do Material como `Unlit/Transparent`. <br />
![](https://i.imgur.com/7OeILBh.png) <br />
É importante verificar se o Wrap Mode do Sprite está como Repeat. <br />
![](https://i.imgur.com/bfzvbEK.png) <br />

### **Configurando as Nuvens**
Para configurar as nuvens devem ser seguidos os mesmos passos de configuração da montanha.
![](https://i.imgur.com/Qgp4rra.png)

### **Criando o Script de Movimentação do Fundo**
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class moveOffset : MonoBehaviour {
    // Definição dos componentes
    private MeshRenderer _meshRenderer;
    private Material _material;
    private Texture _texture;

    // Controladores privados
    private float offset; // Rotação atual do Material
    private float divisor = 1000; // Divisor para decrescer a velocidade de movimentação

    // Definição das variáveis com valores padrões
    public float offsetIncrement = 1; // Incremento da rotação do material por update
    public string sortingLayer = "Background"; // Nome da Layer que o Objeto ficará
    public int orderInLayer = 0; // Ordem da layer que o objeto ficará

    void Start () {
         // Definindo da layer do objeto
	_meshRenderer = GetComponent<MeshRenderer>();
        _meshRenderer.sortingLayerName = sortingLayer;
        _meshRenderer.sortingOrder = orderInLayer;

        _material = _meshRenderer.material; // Material atual do objeto

        divisor = 1/divisor; // Inverte o valor pois o processamento de multiplicação é mais barato
    }
	
    void FixedUpdate () {
        // Incrementa a adição da rotação
        offset += (offsetIncrement * divisor);

        // Define a rotação da textura principal
        _material.SetTextureOffset("_MainTex", new Vector2(offset, 0));
    }
}
```