def setup():
    size(500, 500)
    background(0, 154, 180)  # fundo azul
    
    
    for n in range(2000):
        x = random(0, 500)
        y = random(0, 500)
        
        stroke(300)  # traço branco
        point(x, y)
        
        noStroke()
        fill(60, 60, 60) # preenchimento verde
        text("0", x, y)