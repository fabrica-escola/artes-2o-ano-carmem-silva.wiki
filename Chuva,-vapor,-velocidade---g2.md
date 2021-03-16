```Python

def setup():
    createCanvas(200, 200)
    background(160)

def draw():
    fill('yellow')
    background(200)
    r = sin(frameCount / 60) * 50 + 50
    ellipse(100, 100, r, r)