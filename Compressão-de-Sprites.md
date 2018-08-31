### **Aspectos de Qualidade e Compressão (POT)**

Todas as imagens devem ser modificadas para que respeitem o padrão POT(4), ou seja, a altura e largura deve ser condizente com o um múltiplo de 4, exemplos: 32x64, 64x64, 32x32. Seguindo este padrão as imagens poderão ser comprimidas corretamente pela Unity, otimizando o espaço ocupado pelas mesmas e o consumo de recursos de processamento gráfico (GPU). <br />
Para garantir uma maior compatibilidade com as placas de vídeo deve-se utilizar o `Max Size` como `2048`. <br />

***

### **Propriedades**

* `Texture Type` define a finalidade da textura (Alterando as demais opções):
  * `Default` textura padrão;
  * `Normal Map` textura para detalhamento de profundidade;
  * `Editor GUI and Legacy GUI` textura para interface de usuário, antiga;
  * `Sprite (2D and UI)` textura para sprites e interface de usuário;
  * `Cursor` textura para o cursor do mouse
  * `Cookie` textura para luzes de cena;
  * `Light Map` textura para mapeamento de luz;
  * `Single Channel` textura com apenas um canal.
* `Sprite Mode` define a divisão do sprite:
  * `Single` modo para imagem única;
  * `Multiple` modo para imagem múltipla, SpriteSheet;
  * `Polygon` modo para imagem múltipla com polígonos
* `Packing Tag` define um rótulo para as imagens.
* `Pixels Per Unit` define a densidade de pixels renderizados em uma unidade de espaço.
* `Mesh Type` define a maneira com que a malha será criada
  * `Full rect` Padrão, consumo menor de processamento;
  * `Tight`.
* `Extrude Edges` define a área vazia envolta do objeto.
* `Generate Physics Shape` define o shape para utilização de colisão.

* `Advanced` define questões de armazenação de cor.
* `Alpha is Transparency` define que o alpha é transparente.
* `Generate Mip Maps` define a criação de subversões do sprite para visualização à distância, desmarcado para jogos 2D para que não haja perca de qualidade.
* `Wrap Mode` define a repetição de uma sprite quando aplicada à um material.
* `Filter Mode` define o filtro no sprite:
  * `Bilinear` define que a curta distância terá uma baixa qualidade, para demais jogos;
  * `Point (No Filter)` define que não será feita suavização dos pixels, para Pixel Arts. 
  * `Trilinear` semelhante ao `Bilinear` porém com uma maior distância.

***

### **SpriteSheets**
* `Pivot` é o ponto de referência para questões como distância e rotação de determinado sprite. O `Pivot` pode ser colocado em qualquer parte do Sprite, da forma como for desejado <br />
É possível recortar um SpriteSheet de 3 formas:
1. `Automatic` desta maneira o corte será feito de forma inteligente.
2. `Grid By Cell Size` desta maneira o corte será feito de acordo com o tamanho de célula definido.
3. `Grid By Cell Count` desta maneira o corte será feito de acordo com a quantidade de linhas e colunas.

Referências:
![Pivot](https://i.imgur.com/gb9Al1v.png)
![Slice](https://i.imgur.com/gYiUxhE.png)