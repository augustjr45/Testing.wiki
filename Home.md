import pygame
import random

# Initialize Pygame
pygame.init()

# Screen dimensions
SCREEN_WIDTH = 600
SCREEN_HEIGHT = 400
screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
pygame.display.set_caption("Dodge the Falling Blocks")

# Colors
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
RED = (255, 0, 0)

# Player setup
player_width = 50
player_height = 50
player_x = SCREEN_WIDTH // 2 - player_width // 2
player_y = SCREEN_HEIGHT - player_height - 10
player_velocity = 5

# Block setup
block_width = 50
block_height = 50
block_velocity = 5
blocks = []

# Font for score
font = pygame.font.SysFont("Arial", 24)

# Game loop flag
running = True
clock = pygame.time.Clock()

# Main game loop
while running:
    screen.fill(WHITE)  # Fill the screen with white

    # Handle events
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # Get keys pressed for movement
    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT] and player_x > 0:
        player_x -= player_velocity
    if keys[pygame.K_RIGHT] and player_x < SCREEN_WIDTH - player_width:
        player_x += player_velocity

    # Create new falling blocks
    if random.random() < 0.02:
        block_x = random.randint(0, SCREEN_WIDTH - block_width)
        blocks.append(pygame.Rect(block_x, 0, block_width, block_height))

    # Move and check collision for blocks
    blocks_to_remove = []
    for block in blocks:
        block.y += block_velocity
        if block.colliderect(pygame.Rect(player_x, player_y, player_width, player_height)):
            running = False  # End the game on collision
        if block.y > SCREEN_HEIGHT:
            blocks_to_remove.append(block)

    # Remove blocks that are off-screen
    for block in blocks_to_remove:
        blocks.remove(block)

    # Draw player
    pygame.draw.rect(screen, BLACK, (player_x, player_y, player_width, player_height))

    # Draw falling blocks
    for block in blocks:
        pygame.draw.rect(screen, RED, block)

    # Display the score (blocks avoided)
    score = len(blocks)
    score_text = font.render(f"Score: {score}", True, BLACK)
    screen.blit(score_text, (10, 10))

    # Update the display
    pygame.display.flip()

    # Set the game speed
    clock.tick(60)

# Quit Pygame
pygame.quit()
