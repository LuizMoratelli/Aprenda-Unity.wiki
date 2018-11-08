Criar um GameObject que será a verificação de colisão com o chão.

No FixedUpdate criar um colisor lógico que retorna caso haja colisão, usando OverlapCircle.

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class bunnyController : MonoBehaviour {

    [Header("Componentes do Objeto")]
    private Rigidbody2D _rigidbody;

    [Header("GameObjects Auxiliares")]
    public Transform groundCheck;

    [Header("Atributos do Objeto")]
    public float jumpForce;
    private bool grounded;

    void Start () {
		_rigidbody = GetComponent<Rigidbody2D>();
    }

    void FixedUpdate() {
        // Cria um sensor lógico que retorna um valor na colisão
        grounded = Physics2D.OverlapCircle(groundCheck.position, 0.02f);
    }
	
    void Update () {
        if (Input.GetButtonDown("Jump") && grounded) { 
            _rigidbody.AddForce(new Vector2(0, jumpForce));
        }
    }
}

```