import random
import time
import turtle

#===============================
#        Game  Settings
#===============================
CANNON_STEP = 10
LASER_LENGTH = 20
LASER_SPEED = 20
ALIEN_SPAWN_INTERVAL = 1.2     # seconds
ALIEN_SPEED = 3.5
FRAME_RATE = 30                # Frames per second
TIME_FOR_1_FRAME = 1 / FRAME_RATE

# Important lists
lasers = []
aliens = []

#=====================
#    Creating Screen
#=====================
window = turtle.Screen()
window.setup(0.5, 0.75)
window.bgcolor("black")
window.title("Space Invaders - by Mueed")
window.tracer(0)

#=======================
#     Positions (screen)
#=======================
LEFT = -window.window_width() / 2
RIGHT = window.window_width() / 2
TOP = window.window_height() / 2
BOTTOM = -window.window_height() / 2
FLOOR_LEVEL = 0.9 * BOTTOM
GUTTER = 0.025 * window.window_width()

#=========================
#     Laser Beam Cannon
#=========================
cannon = turtle.Turtle()
cannon.penup()
cannon.color("White")
cannon.shape("square")
cannon.setposition(0, FLOOR_LEVEL)
cannon.cannon_movement = 0

#===============================
# create turtle for writing text
#===============================
text = turtle.Turtle()
text.penup()
text.hideturtle()
text.setposition(LEFT * 0.8, TOP * 0.8)
text.color("white")

# Game Over Turtle
Game_end_text = turtle.Turtle()
Game_end_text.penup()
Game_end_text.hideturtle()
Game_end_text.color("red")

# Laser Beam Cannon Design
#=========================
def draw_cannon():
    cannon.clear()
    cannon.sety(FLOOR_LEVEL)
    cannon.turtlesize(1, 4)
    cannon.stamp()
    
    cannon.sety(FLOOR_LEVEL + 10)
    cannon.turtlesize(1, 1.5)
    cannon.stamp()
    
    cannon.sety(FLOOR_LEVEL + 20)
    cannon.turtlesize(0.8, 0.3)
    cannon.stamp()
    
    cannon.sety(FLOOR_LEVEL)

#===============================
#     Create KeyBindings
#===============================
def move_left():
    cannon.cannon_movement = -1

def move_right():
    cannon.cannon_movement = 1

def stop_cannon_movement():
    cannon.cannon_movement = 0

#======================================
#        Creating Lasers Beam
#======================================
def create_laser():
    laser = turtle.Turtle()
    laser.penup()
    laser.color("red")
    laser.hideturtle()
    laser.setposition(cannon.xcor(), cannon.ycor())
    laser.setheading(90)
    laser.forward(20)
    laser.pendown()
    laser.pensize(5)
    lasers.append(laser)

#=========================================
#      Move Laser Beam
#=========================================
def move_laser(laser):
    laser.clear()
    laser.forward(LASER_SPEED)
    laser.forward(LASER_LENGTH)
    laser.forward(-LASER_LENGTH)

#================================
#        Create Aliens
#================================
def create_alien():
    alien = turtle.Turtle()
    alien.penup()
    alien.turtlesize(1.5)
    alien.setposition(
        random.randint(
            int(LEFT + GUTTER),
            int(RIGHT - GUTTER),
        ),
        TOP,
    )
    alien.shape("turtle")
    alien.setheading(-90)
    alien.color(random.random(), random.random(), random.random())
    aliens.append(alien)

#======================
# Global Sprite Remover
#======================
def remove_sprite(sprite, sprite_list):
    sprite.clear()
    sprite.hideturtle()
    window.update()
    sprite_list.remove(sprite)
    if sprite in turtle.turtles():
        turtle.turtles().remove(sprite)

game_running = False

#===============================
#            Game Loop
#===============================
def run_game():
    global game_running, alien_timer, game_timer, score
    
    # Prevent starting a new loop if already running
    if game_running:
        return

    # Clear lingering sprites on restart
    for laser in lasers:
        laser.clear()
        laser.hideturtle()
    for alien in aliens:
        alien.clear()
        alien.hideturtle()
    lasers.clear()
    aliens.clear()
    
    # Reset state & text
    cannon.setx(0)
    cannon.cannon_movement = 0
    Game_end_text.clear()
    draw_cannon()
    
    alien_timer = time.time()
    game_timer = time.time()
    score = 0
    game_running = True

    while game_running:
        timer_this_frame = time.time()
        time_elapsed = time.time() - game_timer
        
        text.clear()
        text.write(
            f"Time: {time_elapsed:5.1f}s\nScore: {score:5}",
            font=("Courier", 20, "bold"),
        )
        
        new_x = cannon.xcor() + CANNON_STEP * cannon.cannon_movement
        if LEFT + GUTTER <= new_x <= RIGHT - GUTTER:
            cannon.setx(new_x)
            draw_cannon()

        for laser in lasers.copy():
            move_laser(laser)
            if laser.ycor() > TOP:
                remove_sprite(laser, lasers)
                continue

            for alien in aliens.copy():
                if laser.distance(alien) < 20:
                    remove_sprite(laser, lasers)
                    remove_sprite(alien, aliens)
                    score += 1
                    break

        if time.time() - alien_timer > ALIEN_SPAWN_INTERVAL:
            create_alien()
            alien_timer = time.time()

        for alien in aliens:
            alien.forward(ALIEN_SPEED)
            if alien.ycor() < FLOOR_LEVEL:
                game_running = False
                break

        time_for_this_frame = time.time() - timer_this_frame
        if time_for_this_frame < TIME_FOR_1_FRAME:
            time.sleep(TIME_FOR_1_FRAME - time_for_this_frame)
            
        window.update()

    # Game over display
    Game_end_text.color("red")
    Game_end_text.setposition(0, 0)
    Game_end_text.write("GAME OVER", font=("Courier", 40, "bold"), align="center")
    
    Game_end_text.color("green")
    Game_end_text.setposition(0, -40)
    Game_end_text.write("Press w to play again", font=("Courier", 20, "normal"), align="center")
    
# Register keybindings
window.onkeypress(move_left, "Left")
window.onkeypress(move_right, "Right")
window.onkeyrelease(stop_cannon_movement, "Left")
window.onkeyrelease(stop_cannon_movement, "Right")
window.onkeypress(turtle.bye, "q")
window.onkeypress(create_laser, "space")
window.onkeypress(run_game, "w")
turtle.listen()

draw_cannon()
run_game()
turtle.done()
