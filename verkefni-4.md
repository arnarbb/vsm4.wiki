
### það var algört vessen að teingja rassbery pi við tövluna!

1)

teingja takka við adafruit io

vedio:
https://youtu.be/FkzCd__U19w

code:
from Adafruit_IO import *

aio = Client('AlliB','aio_EwSq27IPOG17GG6uxw5vXPAeWguD')


import RPi.GPIO as GPIO

GPIO.setmode(GPIO.BOARD)
GPIO.setup(10, GPIO.OUT)
GPIO.output(10,GPIO.LOW)

#testing

while True:
    if GPIO.input(10):
          print("high")
          num = 1
          aio.send("takki", num)
    else:
         print('LOW')
         num = 0
         aio.send("takki", num)










2)
video:

`rassberypi koðin:`

`import time`
`import RPI.GPIO as GPIO`
`from Adafruit_IO import *`

`GPIO.setmode(GPIO:BOARD)`
`GPIO.setwarning(GPIO:BOARD)`
`GPIO.setup(5 ,GPIO.OUT)`
`while True:`
    `print((data.value)`
    `if data.value == 'ON':`
        `GPIO.output(5, GPIO.HIGH)`
    `elif data.value == 'OFF':`
        `GPIO.output(5, GPIO.LOW)`
        
    `time.sleep(1)`

3)



4)

