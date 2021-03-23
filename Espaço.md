```Python
# espaço(releitura da obra - JP)

preto = color(0)   
lilas = color(200, 162, 200)
branco = color(255)

def setup():
    size(600, 600) 
    background(preto)
    
    for n in range(100000):  
        x = random(50, 250)  
        y = random(50, 550)   
        taxa = 0.5
        cor = lerpColor(lilas, preto, taxa)
        stroke(cor)   
        point(x, y)
        
    for n in range(100000):
        x = random(350, 550)
        y = random(50, 550)
        taxa = 0.5
        cor = lerpColor(lilas, preto, taxa)
        stroke(cor)
        point(x, y)
        
    for n in range(10000):  
        x = random(0, 600)   
        y = random(0, 600)   
        stroke(branco)   
        point(x, y)
    filter(BLUR, 2)
    
    saveFrame("releitura_degrade_espaco.png")


```
![releitura_degrade_espaco](https://user-images.githubusercontent.com/69642539/112176772-2599d480-8bd7-11eb-82d6-dd190f63e993.png)

### Obra Original(Vibrações)
- https://www.espacoarte.com.br/obras/4713-vibracoes?orientacao=todas&pg_desenho=5&tamanho=todos
![espaço](https://user-images.githubusercontent.com/69642539/112178624-ad341300-8bd8-11eb-8684-41bcabeb8c9c.jpg)