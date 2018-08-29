### **Definindo o Frame Rate**
Para que seja possível definir o Frame Rate é necessário desativar o VSync (Atualização Vertical), o contrário também é necessário, ou seja, se desabilitar o VSync é necessário limitar o Frame Rate.
```C#
void Start() {
    // Desabilitando o VSync
    QualitySettings.vSyncCount = 0;
    // Definindo o FrameRate
    Application.targetFrameRate = 30;
}
```