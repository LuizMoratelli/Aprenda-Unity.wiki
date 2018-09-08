### **Configurações do Componente**
1. `Is Trigger` 
    * Desativado: colisão é sólida, objetos se empurram
    * Ativado: funciona como um sensor, um gatilho.

### **Acessando a colisão via Script**
```C#
void OnTriggerEnter2D(Collider2D other) {
    Debug.Log("Bateu");
}
```