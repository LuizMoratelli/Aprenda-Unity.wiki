### **Acessando Objetos**
1. FindObjectOfType(typeof(type)) as type;
```C#
private gameController _gameController;

void Start () {
    _gameController = FindObjectOfType(typeof(gameController)) as gameController;
}
```
2. (type) FindObjectOfType(typeof(type));
```C#
private gameController _gameController;

void Start () {
    _gameController = (gameController) FindObjectOfType(typeof(gameController));
}
```
3. FindObjectOfType(typeof(type)) as type;
```C#
private gameController _gameController;

void Start () {
    _gameController = FindObjectOfType<gameController>();
}
```