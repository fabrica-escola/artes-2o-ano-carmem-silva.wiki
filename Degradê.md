Preenchimento em que uma cor vai se alterando de uma região até se tornar outra cor em outro ponto ou região o preenchimento.

```python
preto = color(0)   
bege = color(255, 228, 181)
vermelho = color(250, 0, 0)

def setup():
    size(600, 600)  # tamanho da area de desenho
    background(preto)  
    
    for n in range(100000):  # repita 100mil vezes
        x = random(50, 550)   # sorteio de um x 
        y = random(50, 550)   # sorteio de um y
        taxa = y / 600
        cor = lerpColor(bege, vermelho, taxa)
        stroke(cor)   # traço, contorno, cor dos pontos
        point(x, y)  # desenha um ponto
```

![degrade_com_pontos](https://user-images.githubusercontent.com/3694604/112159247-b4065a00-8bc7-11eb-8ddc-013049870075.png)
