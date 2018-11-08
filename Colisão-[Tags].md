```C#  
void OnTriggerEnter2D(Collider2D col) {
    switch(col.gameObject.tag) {
        case "collectible":
            gameController.toScore(1);
            Destroy(col.gameObject);
            break;
        case "obstacle":
            gameController.changeScene("Gameover");
            break;
    }
}
```