### **Propriedades**

* `Clear Flags` define o preenchimento do espaço vazio, não utilizado em jogos 2D.
  * `skybox` utiliza um padrão de céu da Unity.
* `Background` define a cor de fundo.
* `Culling Mask` define as camadas que serão visualizadas pela câmera, utilizado para luzes.
* `Projection` define a projeção da câmera.
  * `Orthographic` apenas utiliza-se eixo X e Y, geralmente 2D;
  * `Perspective` utiliza-se os 3 eixos, geralmente 3D.
* `Size` define à área da câmera.
* `Clipping Planes` define a distância de renderização dos objetos.
  * `Near` define a distância mínima;
  * `Far` define a distância máxima;
* `Viewport Rect` define a área útil da tela, utilizado para jogos que dividem a tela.
* `Rendering Path` define a forma de renderização da luz e sombra.
* `Occlusion Culling` possibilita que os elementos não renderizados pela câmera não estejam instanciados.
* `Allow HDR` habilita um formato de cores diferenciado.