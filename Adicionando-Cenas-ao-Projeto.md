### **Adicionando Cenas ao Projeto**
![](https://i.imgur.com/oD2J89o.png)
![](https://i.imgur.com/nPkZB9J.png)
Obs.: A primeira cena (0) será a primeira ao dar Play no jogo.

### **Alterando a cena via Script**
Deve ser adicionada a biblioteca `UnityEngine.SceneManagement`. <br />
Opções de Carregamento de Cena:
1. `SceneManager.LoadScene` muda diretamente para a nova cena enquanto à carrega.
2. `SceneManager.LoadSceneAsync` carrega a cena antes de mudar, usado para telas de loading.

```C#
public void changeScene (string destinationScene) {
    SceneManager.LoadScene(destinationScene);
}
```