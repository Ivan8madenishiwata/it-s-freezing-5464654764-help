import sys

import pygame

# intialize the pygame
pygame.init()

#create the screen
screen = pygame.display.set_mode((800,600))

#title
pygame.display.set_caption("victory")

#logo
icon = pygame.image.load("jack black.png")
pygame.display.set_icon(icon)


#framerate
clock = pygame.time.Clock()

#player
playerImg = pygame.image.load("jotaro.gif").convert(pygame.image.load("jotaro.gif"))
playerX = 370
playerY = 250

def player():
    screen.blit(playerImg, (playerX, playerY))


#game loop
running = True
while running:

    # RGB
    screen.fill((0, 0, 0))

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_LEFT:
                playerX -= 10
            if event.key == pygame.K_RIGHT:
                playerX += 10
            if event.key == pygame.K_UP:
                playerY -= 10
            if event.key == pygame.K_DOWN:
                playerY += 10
            pygame.quit()
            sys.exit()



player()
pygame.display.update()
clock.tick(60)

while True:
    pass

