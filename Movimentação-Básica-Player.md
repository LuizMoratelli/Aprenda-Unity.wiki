### **Movimentação básica em X e Y**
1. Adicionar o componente `Rigidbody 2D` ao `GameObject`. As vezes é necessário marcar o `Freeze Rotation Z` para evitar que o personagem role ao colidir. Caso desejado a `Gravity Scale` pode ser zerada para que o `GameObject` não seja afetado pela gravidade.
2. Script de movimentação:
```C#
public class playerMovement : MonoBehaviour {

    private Rigidbody2D rb;
    public float speed;

	void Start () {
		rb = GetComponent<Rigidbody2D>();
	}
	
	void Update () {
        /**
         * A movimentação pode ser efetuada no Update pois é feito através de um 
         * componente de física ao invés do transform, não sendo afetada pelo FPS.
         */
        // GetAxisRaw retorna um valor inteiro (-1, 0, 1)
        // Horizontal e Vertical são Input Axes padrões da Unity
        // Como estar sendo utilizado velocity não é necessário utilizar Time.deltaTime
        Vector2 movement = new Vector2(Input.GetAxisRaw("Horizontal") * speed, Input.GetAxisRaw("Vertical") * speed);
        rb.velocity = movement;

	}
}
```
3. Definir um valor inicial para `speed`.

***
### BugFix: velocidade dobrada ao movimento na diagonal

```C#
movementInput.Normalize();
//Ou
_rb.velocity = (movementInput * speed).normalized;
```

Referência: https://answers.unity.com/questions/460263/getting-rid-of-double-movement-speed.html
