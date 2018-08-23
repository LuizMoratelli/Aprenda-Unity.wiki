### **Event Function**

Ordem dos Event Function: 

1. `Awake` ocorre antes de todos os demais Event Functions, logo após instanciar o prefab. 
2. `OnEnable` ocorre ao habilitar o objeto.
3. `Start` ocorre antes do primeiro frame, utilizada para inicializar variáveis.
4. `FixedUpdate` ocorre em uma atualização fixa de 0.2s, utilizado para os motores de física.
5. `Update` ocorre a cada frame, variando de acordo com o dispositivo. Pode-se utilizar `time.DeltaTime()` para normalizar essa variação.
6. `LateUpdate`ocorre imediatamente após o `Update`, utilizado para controle de animação, câmera, UI.

> https://docs.unity3d.com/Manual/ExecutionOrder.html