# Python-ping-pong
Easy code for playing pink pong on mobile or PC (specially for mobile )
from kivy.app import App
from kivy.uix.widget import Widget
from kivy.graphics import Rectangle, Color, Ellipse, Line
from kivy.clock import Clock
from kivy.vector import Vector
import random

class PongBall(Widget):
    def __init__(self, **kwargs):
        super(PongBall, self).__init__(**kwargs)
        with self.canvas:
            Color(1, 1, 1)
            self.ball_graphics = Ellipse(pos=self.pos, size=self.size)
        self.bind(pos=self.update_graphics, size=self.update_graphics)

    def update_graphics(self, *args):
        self.ball_graphics.pos = self.pos
        self.ball_graphics.size = self.size

class PongPaddle(Widget):
    def __init__(self, **kwargs):
        super(PongPaddle, self).__init__(**kwargs)
        with self.canvas:
            Color(1, 1, 1)
            self.paddle_graphics = Rectangle(pos=self.pos, size=self.size)
        self.bind(pos=self.update_graphics, size=self.update_graphics)

    def update_graphics(self, *args):
        self.paddle_graphics.pos = self.pos
        self.paddle_graphics.size = self.size

class PongGame(Widget):
    ball = None
    player1 = None
    player2 = None

    def __init__(self, **kwargs):
        super(PongGame, self).__init__(**kwargs)
        
        # Initialize Game Objects
        self.ball = PongBall(size=(30, 30))
        self.player1 = PongPaddle(size=(20, 120))
        self.player2 = PongPaddle(size=(20, 120))
        
        self.add_widget(self.ball)
        self.add_widget(self.player1)
        self.add_widget(self.player2)
        
        self.serve_ball()
        Clock.schedule_interval(self.update, 1.0 / 60.0)

    def on_size(self, *args):
        # Center paddles on window resize
        self.player1.x = 30
        self.player1.y = self.center_y - self.player1.height / 2
        
        self.player2.x = self.width - 50
        self.player2.y = self.center_y - self.player2.height / 2

    def serve_ball(self, vel=(4, 4)):
        self.ball.center = self.center
        self.ball.velocity = vel

    def update(self, dt):
        # Move ball
        self.ball.x += self.ball.velocity[0]
        self.ball.y += self.ball.velocity[1]

        # Bounce off top and bottom
        if self.ball.y < 0 or self.ball.y > self.height - self.ball.height:
            self.ball.velocity = (self.ball.velocity[0], -self.ball.velocity[1])

        # Bounce off player 1 (Left)
        if self.ball.collide_widget(self.player1):
            self.ball.velocity = (-self.ball.velocity[0] * 1.1, self.ball.velocity[1])

        # Bounce off player 2 (Right)
        if self.ball.collide_widget(self.player2):
            self.ball.velocity = (-self.ball.velocity[0] * 1.1, self.ball.velocity[1])

        # Score points
        if self.ball.x < self.x:
            self.serve_ball(vel=(4, random.choice([-3, 3])))
        if self.ball.x > self.width:
            self.serve_ball(vel=(-4, random.choice([-3, 3])))

    def on_touch_move(self, touch):
        # Touch left side controls left paddle, right side controls right paddle
        if touch.x < self.width / 2:
            self.player1.center_y = touch.y
        else:
            self.player2.center_y = touch.y

class PongApp(App):
    def build(self):
        return PongGame()

if __name__ == '__main__':
    PongApp().run()
