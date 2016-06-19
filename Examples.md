## Keyboard Input

- The following creates a callback function that listens for any key to be pressed and logs it to the console.
- The if statement "warps" the sprite to a random location

```js
    game.input.keyboard.onDownCallback = function(e) {                  
        console.log(e);
        if(e.keyCode == 88){
            console.log("warp");
            sprite.visible = false;
            sprite.x = game.rnd.integerInRange(0, game.width);
            sprite.y = game.rnd.integerInRange(0, game.height);
            sprite.visible = true;
            sprite.body.angularVelocity = 0;
        }
    };
```