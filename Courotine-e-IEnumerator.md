### **Explicação**
É uma rotina que coexiste com as normais, podendo ser parada a qualquer momento e não dependendo das atualizações do jogo.

### **Exemplo**
```C#
void Start () {
    // Inicia a corotina
    StartCoroutine("Ola");
}

IEnumerator Ola () {
    // Espera por um segundo antes de prosseguir
    yield return new WaitForSeconds(1);
    Debug.Log("Oi");
    // Chama a própria corotina, entrando em um loop
    StartCoroutine("Ola");
}
```