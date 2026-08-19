import pygame
from sys import exit
import random
import iibjbj
from iibjbj import create_visual, text_object

pygame.init()
pygame.mixer.init()

screen = pygame.display.set_mode((900, 600))
pygame.display.set_caption('Runner')
clock = pygame.time.Clock()
time = 0
v_x = 2
v_y = 0
enemy_speed = 15
gameover_text, gameover_rect = text_object('Game Over!', 'Arial', 60, 'White', True, False, True, (450, 200))
restart_text, restart_rect = text_object('Press the Space Bar to Restart.', 'Arial', 40, 'White', True, False, True, (450, 300))

player, player_rect = create_visual(60, 40, 'Green', (450, 400))
enemey_surface, enemy_rect = create_visual(50, 40, 'Red', (random.randint(0, 900), -10))
sound = pygame.mixer.Sound('/home/mahk/Desktop/Abudi Python/bro.wav')

last_time = pygame.time.get_ticks()
time_limit = 2
allowed_count = True
game_paused = False
movement = True
running = True
space_bar = False
timelaps = True
score = 0

while running:
    screen.fill('Black')
    
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            exit()

    keys = pygame.key.get_pressed()

    if movement == True:
        if keys[pygame.K_UP]: v_x = 0; v_y = -3
        if keys[pygame.K_DOWN]: v_x = 0; v_y = 3
        if keys[pygame.K_RIGHT]: v_x = 3; v_y = 0
        if keys[pygame.K_LEFT]: v_x = -3; v_y = 0

        if game_paused == False: enemy_rect.y += enemy_speed
        else: enemy_rect.y = enemy_rect.y
        sound.stop()

    if space_bar == True:
        if keys[pygame.K_SPACE]:
            enemey_surface, enemy_rect = create_visual(50, 40, 'Red', (random.randint(0, 900), -10))
            movement = True
            game_paused = False
            space_bar = False
            v_x = 3
            timelaps = True
            allowed_count = True
            score = 0
        
    if player_rect.right >= 900: player_rect.right = 900; v_x *= -1
    elif player_rect.left <= 0: player_rect.left = 0; v_x *= -1
        
    if player_rect.top <= 0 :  player_rect.top = 0; v_y *= -1 
    elif player_rect.bottom >= 600: player_rect.bottom = 600; v_y *= -1 
       
    if enemy_rect.y > 600:
        enemey_surface, enemy_rect = create_visual(50, 40, 'Red', (random.randint(0, 900), -10))

    player_rect.x += v_x
    player_rect.y += v_y

    current_time = pygame.time.get_ticks()
    if timelaps:
        if current_time - last_time >= 2000:
            enemy_speed += 1
            last_time = current_time

    if player_rect.colliderect(enemy_rect):
        game_paused = True
        v_x = 0
        v_y = 0
        timelaps = False
        if movement == True:
            sound.play() 
        space_bar = True
        screen.blit(gameover_text, gameover_rect)
        screen.blit(restart_text, restart_rect)
        movement = False
        allowed_count = False
        score = 0
    if allowed_count:
        count = pygame.time.get_ticks()
        if (count - time)  >= 1000:
            time = count
            score += 1
    

    death_score, death_rect = text_object(f'Time: {score}', 'Arial', 20, 'White', True, True, True, (50,50))

    screen.blit(player, player_rect)
    screen.blit(enemey_surface, enemy_rect)
    screen.blit(death_score, death_rect)

    pygame.display.update()

    clock.tick(50)
        

    
    


