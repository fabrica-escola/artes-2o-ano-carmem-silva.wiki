```Python```




def setup():
    size(256, 256)

def draw():
    global x
    vermelho = color(131, 137, 70)
    amarelo = color(179, 206, 222) # color(200, mouseX, mouseY)
    if mousePressed:
        fundo_degrade(vermelho, amarelo)
    else:
        fundo_degrade(amarelo, vermelho)
                               
def fundo_degrade(cor_a, cor_b):
    # LERP - Linear intERPolation 
    # t - amount (quantidade)
    for i in range(256):
        t = i / 255.0 # map(i, 0, 255, 0, 1)
        cor_c = lerpColor(cor_a, cor_b, t)
        stroke(cor_c)
        line(0, i, 256, i)
´´´
        