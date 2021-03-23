```Python
# g0(releitura da obra)

#branco = color(255, 255, 255) # Vermelho R=255, Verde G=255, Azul B=255
preto = color(0)   
bege = color(255, 228, 181)
outro_bege = color(250, 235, 215)

def setup():
    size(600, 600)  # tamanho da area de desenho
    background(176, 196, 222)  # cor de fundo (azul clarinho)
    
    for n in range(100000):  # repita 100mil vezes
        x = random(0, 600)   # sorteio de um x 
        y = random(0, 600)   # sorteio de um y
        stroke(outro_bege)   # traço, contorno, cor dos pontos
        point(x, y)  # desenha um ponto

    fill(preto) # preenchimento (cor do texto)
    textSize(50) # tamanho do texto
    text("Trem", 400, 400) # escrevendo um texto
    
    for n in range(25): # repete 25 vezes com n começando em 0 (vai até 24)
        fill(bege)
        textSize(20)
        # repare no deslocamento da palavra "ponte" multicando a posição por n
        text("ponte", 400 + n * 20, 250 + n * 50)

```
![imagem do grupo 0](https://user-images.githubusercontent.com/3694604/112145922-b8c41180-8bb9-11eb-80b8-8fad34738de3.png)
