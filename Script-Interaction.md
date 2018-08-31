## **Maneiras de Interagir**
Considerando o objetoA como privado e objetoB como público que fará acesso e atribuição de valores sobre objetoA. <br />

1. Instance
```c#
public class objetoA : MonoBehaviour {
    public static objetoA instance;
    public string nome;

    private void Awake() {
        instance = this;
    }
}
```
```c#
public class objetoB : MonoBehaviour {
    public GameObject objA;

    void Start () {
        objetoA.instance.nome = "Nome";
    }
}
```
Obs.: Nesse caso a instancia precisa ser obrigatoriamente `static` e os atributos mutáveis `public`. <br />

2. GetComponent
```c#
public class objetoA : MonoBehaviour {
    public string nome;
}
```
```c#
public class objetoB : MonoBehaviour {
    public GameObject objA;
    public objetoA scriptA;

    void Start () {
        scriptA = objA.GetComponent<objetoA>();
        // Pode-se realizar a busca e atribuição dinamicamente
        // GameObject.Find("nomeObjeto").GetComponent("nomeComponente");
        scriptA.nome = "Nome";
    }
}
```
Obs.: Nesse caso os atributos mutáveis precisam ser obrigatoriamente`public`. <br />

3. SendMessage
```c#
public class objetoA : MonoBehaviour {
    private string nome;

    void alterarNome(string novoNome) {
       this.nome = novoNome;
    }
}
```
```c#
public class objetoB : MonoBehaviour {

    public GameObject objA;

	void Start () {
        objA.SendMessage("alterarNome", "Nome");
	}
}
```
Obs.: Nesse caso mesmo os atributos mutáveis podem ser `private` <br />

4. FindObjectsOfType
```c#
public class objetoA : MonoBehaviour {
    public string nome;
}
```

```c#
public class objetoB : MonoBehaviour {

    public objetoA objA;

    void Start () {
        objA = FindObjectOfType<objetoA>();
        objA.nome = "Nome";
    }
}
```
Obs.: Nesse caso os atributos mutáveis precisam ser obrigatoriamente`public`. <br />
5. Properties 
```C#
public class Player : MonoBehaviour {

    public float speed { get; set ;}
}

public class _GameController: MonoBehaviour {

    public Player player;

    void Start () {
        player.speed = 3;
    }
}
``` 

***
