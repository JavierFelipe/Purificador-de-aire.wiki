## Diagrama de flujo sobre las diferentes tareas que realiza el proyecto

## Código sobre las diferentes pruebas unitarias de sensores y actuadores
`#Sensores MQ-135
from machine import Pin, ADC
import utime
from time import sleep
import math

ledRojo = Pin(26, Pin.OUT)
ledAmarillo = Pin(14, Pin.OUT)
ledVerde = Pin(12, Pin.OUT)

ro_mq135 = 57

ValorDelSensor = 1

sensor = ADC(Pin(32))

sensor.width(ADC.WIDTH_10BIT)
sensor.atten(ADC.ATTN_11DB)

#Pruebas
a = 1

while a != 100:
    
    a += 1
    
Lectura de la resistencia Ro para el sensor MQ-135
    
    lectura = int(sensor.read())
    
    ValorDelSensor = ValorDelSensor + lectura
    ValorDelSensor = ValorDelSensor/100
    Voltaje_rs= (ValorDelSensor)/(4094 * 5)
    rs_aire = 20 *((5/Voltaje_rs - 1))
    ro = rs_aire/3.8
    
    
    print(f"Valor sensor {ValorDelSensor}")
    
    print(f"Volt_sensor {Voltaje_rs}")
    
    print(f"Ro {ro}")
    
    utime.sleep(1)`

## Diagramas o código explicado sobre el cómo interactúa con otras interfaces

## Otros códigos y plataformas usadas 