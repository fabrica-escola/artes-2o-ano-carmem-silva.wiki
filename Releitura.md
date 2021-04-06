
![image](https://user-images.githubusercontent.com/69967727/113739098-d8892880-96d5-11eb-8162-ef02b19c0c39.png)

```Python 

def setup():
    size(450, 256) # area de desenho 256 largura x 256 altura
    # neste momento são inventadas duas variáveis automágicamente
    # width (largura da tela), height (altura da tela)

def draw():
    vermelho = color(201, 55, 55) 
    rosa = color(108, 83, 108) # color(200, mouseX, mouseY)
    if mousePressed:
        fundo_degrade_vertical(vermelho, rosa)
    else:
        fundo_degrade_vertical(vermelho , rosa)
                               
def fundo_degrade_vertical(cor_a, cor_b):
    # LERP - Linear intERPolation 
    # t - amount (quantidade)
    for i in range(height):
        t = i / float(height) # map(i, 0, 255, 0, 1)
        print(t)
        cor_c = lerpColor(cor_a, cor_b, t)
        stroke(cor_c)  # cor da linha (traço)
        line(0, i, width, i) # line(x1, y1, x2, y2)

def fundo_degrade_vertical(cor_a, cor_b):
    # LERP - Linear intERPolation 
    # t - amount (quantidade)
    for i in range(width):
        t = i / float(width) # map(i, 0, 255, 0, 1)
        print(t)
        cor_c = lerpColor(cor_a, cor_b, t)
        stroke(cor_c)  # cor da linha (traço)
        line(i, 0, i, height) # line(x1, y1, x2, y2)
        
def keyPressed():
    saveFrame("g3.png")

```






