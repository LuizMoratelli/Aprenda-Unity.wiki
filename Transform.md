### **Manipulando o componente**
```c#
// Define o nome do objeto
this.gameObject.name = "Nome do Objeto";
// Exibe o nome do objeto
print(this.gameObject.name);

// Exibe o estado do objeto
print(this.gameObject.activeSelf);

// Define a posição do objeto atual (x, y, z)
// Obrigatoriamente deve ser informada através de um Vector3
this.transform.position = new Vector3(10, 0, 0);
// Exibe a posição do objeto atual
print(this.transform.position);

// Define a escala do objeto (x, y, z)
// Obrigatoriamente deve ser informada através de um Vector3
this.transform.localScale = new Vector3(2, 2, 2);

// Exibe a tag atual do objeto
print(this.gameObject.tag);

// Desativa o objeto
this.gameObject.SetActive(false);
```

***
### **Propriedades**

* `Position` define a posição tridimensional do objeto.
* `Rotation` define a rotação tridimensional do objeto.
* `Scale` define a escala tridimensional do objeto.

***

### **Propriedades do Objeto**

* `Name` define o nome do objeto.
* `isEnabled` define se o objeto está ativo ou não.
* `Tag` define a tag do objeto, utilizado em colisões.
* `Layer` define a layer do objeto, utilizado em colisões e luz.
