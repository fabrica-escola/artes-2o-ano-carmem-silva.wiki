```Python
# g0(releitura da obra)

preto = color(0)
bege = color(255,228,181)

def setup():
    size(600, 600)
    background(176, 196, 222)
    
    for n in range(100000):
        x = random(0, 600)
        y = random(0, 600)
        stroke(250,235,215)
        point(x, y)
        
    fill(preto)
    textSize(50)
    text("Trem", 400, 400)
    
    for n in range(25):
        fill(bege)
        textSize(20)
        text("ponte", 400 + n * 20, 250 + n * 50)

```
![imagem do grupo 0](https://user-images.githubusercontent.com/3694604/112145922-b8c41180-8bb9-11eb-80b8-8fad34738de3.png)
