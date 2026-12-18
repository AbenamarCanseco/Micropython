# ESP32 Academy — MicroPython y Thonny

Ruta de aprendizaje de principiante a avanzado en programación de microcontroladores, electrónica, IoT y sistemas embebidos.

| Característica | Descripción |
|---|---|
| Microcontrolador | ESP32 |
| Lenguaje | MicroPython |
| IDE | Thonny |
| Nivel | Principiante a avanzado |
| Duración | 24 semanas |
| Dedicación | 7 horas semanales, 168 horas totales |
| Metodología | 30 % teoría y 70 % práctica |
| Proyectos | 100 |
| Idioma | Español |

## 1. Objetivo general

Aprender a programar el ESP32 de manera independiente, comprender su hardware y desarrollar dispositivos electrónicos, servidores web, sistemas de monitoreo, aplicaciones IoT y sistemas embebidos. La finalidad no es copiar códigos, sino escribirlos, modificarlos, detectar errores y desarrollar proyectos propios.

Se toma como referencia un ESP32 clásico de desarrollo con Wi-Fi y Bluetooth. Los pines y las funciones pueden variar en ESP32-C3, S3 y S2.

## 2. Mapa de aprendizaje

1. Fundamentos: MicroPython, Thonny y arquitectura ESP32.
2. Electrónica digital: GPIO, entradas, salidas y PWM.
3. Sensores y actuadores: ADC, I2C, SPI y UART.
4. Conectividad: Wi-Fi, Bluetooth y redes.
5. Desarrollo web: HTML, CSS, JavaScript y servidores.
6. IoT: MQTT, APIs y almacenamiento.
7. Sistemas avanzados: multitarea, seguridad y optimización.
8. Desarrollo profesional: diseño de dispositivos y proyecto final.

## 3. Materiales necesarios

Puedes comenzar únicamente con tu ESP32, computadora y cable USB de datos.

| Componente | Cantidad | Prioridad |
|---|---:|---|
| ESP32 | 1 | Indispensable |
| Cable USB de datos | 1 | Indispensable |
| Protoboard | 1 | Alta |
| Cables Dupont | 40 | Alta |
| LED de colores | 10 | Alta |
| Resistencias 220 y 330 Ω | 20 | Alta |
| Resistencias 10 kΩ | 10 | Alta |
| Pulsadores | 5 | Alta |
| Potenciómetro 10 kΩ | 1 | Alta |
| Multímetro digital | 1 | Alta |
| Buzzer | 1 | Media |
| DHT22 | 1 | Media |
| HC-SR04 | 1 | Media |
| OLED SSD1306 | 1 | Media |
| Servo SG90 | 1 | Media |
| Sensor PIR | 1 | Media |
| RFID RC522 | 1 | Media |
| Módulo microSD | 1 | Baja |
| BME280 | 1 | Baja |
| RTC DS3231 | 1 | Baja |
| MOSFET de nivel lógico | 2 | Media |
| Módulo relevador compatible | 1 | Media |

Presupuesto orientativo: $700–$1,500 MXN en componentes adicionales. No es una cotización verificada.

## 4. Conociendo el ESP32

El ESP32 es un microcontrolador de Espressif Systems que permite ejecutar programas, controlar componentes y comunicarse con otros dispositivos.

| Concepto | Función |
|---|---|
| GPIO | Entradas y salidas digitales |
| ADC | Lectura de señales analógicas |
| PWM | Control de potencia, brillo y posición |
| UART | Comunicación serial |
| I2C | Comunicación con sensores y pantallas |
| SPI | Comunicación con periféricos |
| Wi-Fi | Conectividad inalámbrica |
| BLE | Bluetooth de bajo consumo |
| Flash | Almacenamiento de programas |
| RAM | Memoria temporal |
| RTC | Funciones de tiempo y bajo consumo |
| Watchdog | Recuperación ante bloqueos |

### Pines recomendados (ESP32 clásico)

| GPIO | Aplicación |
|---|---|
| 2 | LED integrado, si existe; pin de arranque |
| 4 | Entrada o salida digital; considerar arranque |
| 13 | LED o pulsador |
| 18, 19, 23 | GPIO o SPI |
| 21 | I2C SDA |
| 22 | I2C SCL |
| 25, 26 | PWM o salida digital |
| 27 | Entrada o salida digital |
| 32, 33 | Entrada analógica |
| 34, 35 | Exclusivamente entradas |

### Precauciones eléctricas

- GPIO de 3.3 V; no aplicar 5 V directamente.
- No conectar motores directamente a GPIO; usar controlador y alimentación adecuada.
- Evitar GPIO 6–11, normalmente reservados para flash.
- GPIO 34 y 35 no tienen resistencias internas pull-up ni pull-down.
- Evitar alterar pines de configuración de arranque.
- Usar ADC1 cuando se emplea Wi-Fi en el ESP32 clásico.
- Adaptar la señal ECHO de 5 V de un HC-SR04 antes de conectarla al ESP32.
- No trabajar directamente con instalaciones de 127 o 220 V.

## 5. Configuración del entorno de desarrollo

### 5.1 Software

| Software | Enlace |
|---|---|
| Thonny | https://thonny.org/ |
| MicroPython | https://micropython.org/download/ |
| CP210x | https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers |
| CH340 | https://www.wch.cn/downloads/CH341SER_EXE.html |
| Git (opcional) | https://git-scm.com/ |

### 5.2 Configuración de Thonny

1. Conecta el ESP32 por USB.
2. Abre Thonny.
3. Entra en Herramientas > Opciones > Intérprete.
4. Selecciona MicroPython (ESP32) y el puerto COM correspondiente.
5. Instala el firmware correspondiente a tu placa si todavía no lo tienes.
6. Reinicia la conexión y comprueba la consola Shell.

```python
print("Hola, ESP32")
```

Resultado esperado: `Hola, ESP32`. Si MicroPython ya funciona, no reinstales el firmware.

### 5.3 Archivos importantes

| Archivo | Función |
|---|---|
| boot.py | Configuración inicial |
| main.py | Programa de ejecución automática |
| config.py | Configuraciones |
| secrets.py | Credenciales privadas |
| index.html | Interfaz web |
| style.css | Diseño |
| app.js | JavaScript |
| lib/ | Bibliotecas |
| data.json | Datos |

Solo `boot.py` y `main.py` tienen comportamiento especial durante el arranque. No publiques `secrets.py` en GitHub.

### 5.4 Atajos

| Comando | Función |
|---|---|
| F5 | Ejecutar |
| Ctrl+F2 | Detener o reiniciar ejecución |
| Ctrl+S | Guardar |
| Ctrl+O | Abrir |
| Ctrl+N | Nuevo archivo |
| Ctrl+C en Shell | Interrumpir programa |
| Ctrl+D en Shell | Reinicio lógico |

## 6. Plan de estudios de 24 semanas

### Módulo 1. Fundamentos de MicroPython (semanas 1–3)

| Semana | Temas | Práctica |
|---|---|---|
| 1 | Variables, tipos, operadores y comentarios | Calculadora |
| 2 | Condicionales, ciclos y lógica | Contador |
| 3 | Funciones, listas, diccionarios y excepciones | Menú |

Temario: variables, constantes, enteros, decimales, cadenas, booleanos, operadores aritméticos y lógicos, `if`, `elif`, `else`, `for`, `while`, funciones, listas, diccionarios, módulos, `try` y `except`.

```python
temperatura = 35
if temperatura >= 30:
    print("Temperatura alta")
elif temperatura >= 20:
    print("Temperatura normal")
else:
    print("Temperatura baja")
```

**Evaluación:** clasificador de temperaturas con alertas.

### Módulo 2. Electrónica digital y GPIO (semanas 4–6)

| Semana | Temas | Práctica |
|---|---|---|
| 4 | Entradas y salidas | LED intermitente |
| 5 | Pulsadores, resistencias y rebotes | Interruptor digital |
| 6 | PWM, temporización y máquinas de estados | Semáforo inteligente |

Bibliotecas: `machine.Pin`, `machine.PWM`, `machine.Timer`, `time`.

```python
from machine import Pin
from time import sleep

led = Pin(23, Pin.OUT)
while True:
    led.on()
    sleep(1)
    led.off()
    sleep(1)
```

**Evaluación:** semáforo de tres LED, pulsador peatonal y tiempos configurables.

### Módulo 3. Sensores y actuadores (semanas 7–9)

| Semana | Temas | Práctica |
|---|---|---|
| 7 | ADC, potenciómetros, sensores analógicos | Medidor de iluminación |
| 8 | I2C, SPI y UART | OLED |
| 9 | Servos, transistores y actuadores | Control de posición |

Bibliotecas: `machine.ADC`, `machine.I2C`, `machine.SPI`, `machine.UART`, `machine.PWM`.

```python
from machine import Pin, ADC
from time import sleep

sensor = ADC(Pin(34))
sensor.atten(ADC.ATTN_11DB)
while True:
    print("Lectura:", sensor.read())
    sleep(0.5)
```

La lectura predeterminada de 12 bits del ESP32 clásico normalmente va de 0 a 4095. No representa una medición precisa de voltaje sin calibración.

**Evaluación:** estación de monitoreo con sensores y OLED.

### Módulo 4. Wi-Fi, Bluetooth y redes (semanas 10–12)

| Semana | Temas | Práctica |
|---|---|---|
| 10 | IP, MAC, DHCP y Wi-Fi | Conexión doméstica |
| 11 | STA y AP | Red privada |
| 12 | Sockets, HTTP y BLE | Comunicación inalámbrica |

Conceptos: IP, MAC, puertos, TCP, UDP, cliente-servidor, HTTP, STA, AP, BLE, autenticación y seguridad.

```python
import network
import time

wifi = network.WLAN(network.STA_IF)
wifi.active(True)
wifi.connect("TU_RED", "TU_CONTRASENA")
inicio = time.ticks_ms()
while not wifi.isconnected():
    if time.ticks_diff(time.ticks_ms(), inicio) > 15000:
        print("Tiempo de conexión agotado")
        break
    time.sleep(0.5)
if wifi.isconnected():
    print("Conectado correctamente")
    print("Configuración:", wifi.ifconfig())
```

**Evaluación:** red privada de laboratorio y comunicación con el teléfono. Realizar prácticas únicamente en redes y dispositivos propios o autorizados.

### Módulo 5. Desarrollo web (semanas 13–15)

| Semana | Temas | Práctica |
|---|---|---|
| 13 | HTML y CSS | Primera página |
| 14 | JavaScript, HTTP y JSON | Panel de control |
| 15 | Servidor web y rutas | Dashboard de sensores |

| Tecnología | Aplicación |
|---|---|
| MicroPython | Hardware |
| HTML | Estructura |
| CSS | Diseño |
| JavaScript | Interactividad |
| JSON | Intercambio de datos |
| HTTP | Comunicación cliente-servidor |

```text
Celular / navegador <-- Wi-Fi / HTTP --> ESP32 <---> Sensores y LED
```

```text
ESP32-Web/
├── boot.py
├── main.py
├── config.py
├── secrets.py
├── index.html
├── style.css
├── app.js
└── lib/
```

**Evaluación:** dashboard móvil para controlar dispositivos, visualizar sensores y modificar parámetros.

### Módulo 6. Internet de las cosas (semanas 16–18)

| Semana | Temas | Práctica |
|---|---|---|
| 16 | MQTT | Sensor conectado |
| 17 | APIs REST | Estación conectada |
| 18 | Almacenamiento y automatización | Historial |

| Herramienta | Función |
|---|---|
| Mosquitto | Broker MQTT |
| MQTT Explorer | Visualización de mensajes |
| Node-RED | Automatización |
| Home Assistant | Domótica |
| ThingsBoard | Plataforma IoT |
| InfluxDB | Base de datos temporal |
| Grafana | Visualización |

Estas herramientas normalmente se ejecutan en una computadora, servidor o Raspberry Pi.

```text
Sensores --> ESP32 --> Broker MQTT --> Node-RED --> Base de datos
Actuadores <-- ESP32                       └-----> Dashboard
```

**Evaluación:** transmitir mediciones, almacenarlas y mostrar gráficas históricas.

### Módulo 7. Programación avanzada (semanas 19–21)

| Semana | Temas | Práctica |
|---|---|---|
| 19 | Programación orientada a objetos | Biblioteca de dispositivos |
| 20 | asyncio, interrupciones y multitarea | Tareas concurrentes |
| 21 | Memoria, watchdog y energía | Dispositivo autónomo |

Temario: clases, objetos, modularización, máquinas de estados, interrupciones, programación no bloqueante, tareas asíncronas, recolección de memoria, excepciones, reconexión, watchdog, deep sleep, light sleep y optimización.

```python
import asyncio
from machine import Pin

led1 = Pin(23, Pin.OUT)
led2 = Pin(25, Pin.OUT)

async def parpadear(led, intervalo):
    while True:
        led.value(not led.value())
        await asyncio.sleep(intervalo)

async def main():
    asyncio.create_task(parpadear(led1, 1))
    asyncio.create_task(parpadear(led2, 0.3))
    while True:
        await asyncio.sleep(1)

asyncio.run(main())
```

**Evaluación:** controlar varios sensores, actuadores y conexiones simultáneamente.

### Módulo 8. Desarrollo profesional (semanas 22–24)

| Semana | Temas | Práctica |
|---|---|---|
| 22 | Arquitectura y Git | Proyecto modular |
| 23 | Seguridad, pruebas y documentación | Prototipo |
| 24 | Integración | Proyecto final |

Competencias: diagramas electrónicos, selección de componentes, bibliotecas propias, documentación, interfaces web, IoT, protección de credenciales, manejo de fallos, Git y GitHub, prototipos reproducibles, consumo energético, carcasas y PCB.

## 7. Catálogo de 100 proyectos

### Nivel 1. Principiante

| N.º | Proyecto | Aprendizaje o componentes |
|---:|---|---|
| 01 | Hola mundo | Shell |
| 02 | LED intermitente | GPIO |
| 03 | LED con intervalo de 5 segundos | Temporización |
| 04 | Encendido mediante pulsador | Entradas digitales |
| 05 | Interruptor digital | Booleanos |
| 06 | Semáforo básico | Secuencias |
| 07 | Semáforo peatonal | Condicionales |
| 08 | Contador de pulsaciones | Contadores |
| 09 | Control de brillo LED | PWM |
| 10 | LED RGB | Colores |
| 11 | Generador de código Morse | Funciones |
| 12 | Alarma con buzzer | Señales digitales |
| 13 | Dado electrónico | Aleatoriedad |
| 14 | Juego de reflejos | Medición de tiempo |
| 15 | Juego Simón dice | Listas |
| 16 | Cronómetro digital | Temporizadores |
| 17 | Cuenta regresiva | Ciclos |
| 18 | Luces secuenciales | Arreglos |
| 19 | Indicador de nivel con LED | Condicionales |
| 20 | Cerradura simulada con pulsadores | Estados |

### Nivel 2. Electrónica y sensores

| N.º | Proyecto | Aprendizaje o componentes |
|---:|---|---|
| 21 | Termómetro digital | DHT22 |
| 22 | Medidor de humedad ambiental | DHT22 |
| 23 | Estación meteorológica | BME280 |
| 24 | Medidor de distancia | HC-SR04 y adaptación de nivel |
| 25 | Detector de movimiento | PIR |
| 26 | Lámpara automática | LDR |
| 27 | Monitor de humedad de suelo | Sensor capacitivo |
| 28 | Riego automático | Sensor y bomba con controlador |
| 29 | Detector experimental de humo | MQ-2 |
| 30 | Monitor experimental de gases | MQ-135 |
| 31 | Control de servomotor | SG90 |
| 32 | Barrera de estacionamiento | Servo y sensor |
| 33 | Reloj digital | DS3231 |
| 34 | Pantalla de información | SSD1306 |
| 35 | Medidor de voltaje de baja tensión | Divisor resistivo |
| 36 | Medidor de corriente continua | INA219 |
| 37 | Detector de vibraciones | SW-420 |
| 38 | Brújula electrónica | Magnetómetro |
| 39 | Inclinómetro digital | MPU6050 |
| 40 | Cerradura electrónica de laboratorio | RC522 |

Los detectores de gases y humo son experimentales y no sustituyen equipos certificados.

### Nivel 3. Wi-Fi y desarrollo web

| N.º | Proyecto | Aprendizaje o componentes |
|---:|---|---|
| 41 | Escáner de redes Wi-Fi visibles | Redes inalámbricas |
| 42 | Punto de acceso privado | AP |
| 43 | Conexión a Wi-Fi doméstico | STA |
| 44 | Servidor web básico | HTTP |
| 45 | Control LED desde celular | HTML |
| 46 | Control RGB desde navegador | CSS y PWM |
| 47 | Control remoto de servomotor | JavaScript |
| 48 | Dashboard de temperatura | JSON |
| 49 | Monitor web de humedad | Sensores |
| 50 | Estación meteorológica web | Integración |
| 51 | Portal informativo de laboratorio | Redes locales |
| 52 | Panel de configuración Wi-Fi | Formularios |
| 53 | Servidor de archivos pequeños | Archivos |
| 54 | API REST de sensores | Endpoints |
| 55 | Monitor de disponibilidad de equipos propios | Diagnóstico |
| 56 | Chat local básico | Comunicación |
| 57 | Control de iluminación de baja tensión | Domótica |
| 58 | Notificaciones locales | HTTP |
| 59 | Dashboard con autenticación local | Seguridad básica |
| 60 | Centro de control de dispositivos | Arquitectura web |

### Nivel 4. IoT y automatización

| N.º | Proyecto | Aprendizaje o componentes |
|---:|---|---|
| 61 | Publicador MQTT | MQTT |
| 62 | Suscriptor MQTT | MQTT |
| 63 | Control mediante MQTT | Mosquitto |
| 64 | Estación meteorológica remota | IoT |
| 65 | Historial de temperatura | InfluxDB |
| 66 | Dashboard de sensores | Grafana |
| 67 | Domótica | Home Assistant |
| 68 | Automatización visual | Node-RED |
| 69 | Monitor de consumo de corriente continua | INA219 |
| 70 | Invernadero inteligente | Sensores múltiples |
| 71 | Alimentador automático de mascotas | Servo y RTC |
| 72 | Inventario RFID | RFID |
| 73 | Registro de asistencia experimental | RFID |
| 74 | Monitor de nivel de agua | Ultrasonido |
| 75 | Control automático de depósito | Sensores de nivel |
| 76 | Estacionamiento inteligente | Distancia |
| 77 | Alarma de apertura de puertas | Sensor magnético |
| 78 | Monitor ambiental experimental | Sensores ambientales |
| 79 | Estación de telemetría | MQTT y almacenamiento |
| 80 | Red distribuida de sensores | Varios ESP32 |

### Nivel 5. Avanzado y profesional

| N.º | Proyecto | Aprendizaje o componentes |
|---:|---|---|
| 81 | Consola portátil de minijuegos | TFT y botones |
| 82 | Terminal de comandos portátil | Pantalla y teclado |
| 83 | Multiherramienta electrónica | Sensores y pantalla |
| 84 | Robot controlado por Wi-Fi | Motores y controlador |
| 85 | Robot seguidor de línea | Infrarrojos |
| 86 | Robot autónomo anticolisiones | Sensores y motores |
| 87 | Controlador PID de temperatura | Sensor y actuador de baja tensión |
| 88 | Registrador autónomo | MicroSD y RTC |
| 89 | Estación meteorológica solar | Batería y controlador de carga |
| 90 | Comunicación LoRa | Módulo LoRa |
| 91 | Dispositivo GPS | GPS |
| 92 | Monitor BLE de dispositivos propios | BLE |
| 93 | Teclado inalámbrico BLE | Firmware compatible y botones |
| 94 | Asistente de IA | API o servidor externo |
| 95 | Asistente de voz | Micrófono I2S y servidor externo |
| 96 | Reconocimiento de imágenes | Cámara y recursos adecuados |
| 97 | Gateway Modbus | RS485 |
| 98 | Controlador programable experimental | E/S protegidas |
| 99 | Dispositivo IoT con PCB personalizada | Diseño electrónico |
| 100 | ESP32 Lab Station | Integración completa |

Los proyectos de cámara, audio, BLE HID e IA pueden requerir ESP32-S3 con PSRAM, bibliotecas específicas, firmware personalizado o servidor externo.

## 8. Doce proyectos indispensables

1. LED intermitente: controlar hardware.
2. Semáforo inteligente: secuencias y lógica.
3. Control de brillo: PWM.
4. Estación meteorológica: sensores.
5. Pantalla OLED: I2C.
6. Servomotor: actuadores.
7. Punto de acceso Wi-Fi: redes.
8. Servidor web: hardware y software.
9. Dashboard móvil: interfaces.
10. Sistema MQTT: IoT.
11. Sistema multitarea: robustez.
12. ESP32 Lab Station: integración.

## 9. Primera clase oficial — Control de una salida digital

**Nivel:** principiante. **Duración:** 45 minutos.

**Objetivo:** controlar un componente físico mediante instrucciones de MicroPython.

### Materiales

| Componente | Cantidad |
|---|---:|
| ESP32 | 1 |
| LED | 1 |
| Resistencia 330 Ω | 1 |
| Protoboard | 1 |
| Cables | 2 |

### Conexión

```text
GPIO 23 ----[330 Ω]---- ánodo LED
                       cátodo LED ---- GND
```

### Código completo: main.py

```python
# ESP32 ACADEMY — Proyecto 002: LED intermitente
from machine import Pin
from time import sleep

led = Pin(23, Pin.OUT)

while True:
    led.on()
    print("LED encendido")
    sleep(5)
    led.off()
    print("LED apagado")
    sleep(5)
```

Guarda el archivo en el dispositivo desde Thonny para que se ejecute al arrancar. Usa F5 para probarlo y Ctrl+C en Shell para detenerlo.

| Instrucción | Explicación |
|---|---|
| from machine import Pin | Importa controlador de pines |
| from time import sleep | Importa espera |
| Pin(23, Pin.OUT) | Configura salida |
| while True | Ciclo infinito |
| led.on() | Activa salida |
| led.off() | Desactiva salida |
| sleep(5) | Espera cinco segundos |
| print() | Muestra información en Thonny |

### Temporización y simulación conceptual

```text
HIGH  ┌──────┐      ┌──────┐
LOW ──┘      └──────┘      └──────
       5 s     5 s    5 s
```

Para un intervalo `t` igual en encendido y apagado, el periodo es `2*t` y la frecuencia es `1/(2*t)`. Con 5 segundos, el periodo es 10 s y la frecuencia 0.1 Hz. Puedes modificar el GPIO a 23, 25, 26 o 27 en el ESP32 clásico, y el intervalo a cualquier valor positivo.

### Ejercicios

- [ ] Cambiar el intervalo a un segundo.
- [ ] Encender dos segundos y apagar cinco.
- [ ] Parpadear exactamente diez veces.
- [ ] Mostrar el número de parpadeos en consola.
- [ ] Agregar un segundo LED con su resistencia.
- [ ] Alternar ambos LED.
- [ ] Crear una función `parpadear()`.

Intenta resolverlos antes de consultar una solución.

## 10. Proyecto final — ESP32 Lab Station

Estación portátil multifuncional que integra los conocimientos anteriores.

| Función | Descripción |
|---|---|
| Pantalla | Menú y datos |
| Wi-Fi | Conexión inalámbrica |
| Bluetooth | Comunicación compatible |
| Servidor web | Acceso móvil |
| Escáner I2C | Detectar periféricos conectados |
| Monitor GPIO | Lectura de entradas |
| Generador PWM | Control de señales |
| Monitor ADC | Lectura analógica |
| Estación ambiental | Temperatura y humedad |
| Registrador | Almacenamiento |
| MQTT | IoT |
| Batería | Portabilidad |
| Carcasa | Diseño personalizado |

```text
ESP32-Lab-Station/
├── boot.py
├── main.py
├── config.py
├── secrets.py
├── README.md
├── lib/
│   ├── display.py
│   ├── sensors.py
│   ├── gpio_control.py
│   ├── wifi_manager.py
│   ├── mqtt_client.py
│   ├── storage.py
│   └── web_server.py
├── web/
│   ├── index.html
│   ├── style.css
│   └── app.js
└── data/
    └── measurements.json
```

| Componente | Estimación MXN |
|---|---:|
| ESP32 | $150 |
| OLED o TFT | $250 |
| Sensores | $250 |
| Botones y componentes | $100 |
| Batería, protección y carga | $250 |
| Carcasa | $200 |
| Material adicional | $150 |
| **Total** | **$1,350** |

El concepto y presupuesto son orientativos; no constituyen un diseño electrónico definitivo.

## 11. Método de estudio semanal

| Día | Actividad | Duración |
|---|---|---|
| Lunes | Teoría | 60 min |
| Martes | Programación | 90 min |
| Miércoles | Conexiones electrónicas | 90 min |
| Jueves | Proyecto | 120 min |
| Viernes | Pruebas y documentación | 60 min |
| Sábado | Práctica opcional | Libre |
| Domingo | Descanso | — |

**Total:** 7 horas semanales; 168 horas en 24 semanas.

| Área | Distribución aproximada |
|---|---:|
| Programación | 30 % |
| Electrónica | 25 % |
| Proyectos | 25 % |
| Redes e IoT | 15 % |
| Documentación | 5 % |

## 12. Seguimiento de aprendizaje

Marca cada módulo cuando puedas realizar sus prácticas de manera independiente.

- [ ] Fundamentos de MicroPython
- [ ] Electrónica digital y GPIO
- [ ] Sensores y actuadores
- [ ] Wi-Fi, Bluetooth y redes
- [ ] Desarrollo web
- [ ] Internet de las cosas
- [ ] Programación avanzada
- [ ] Desarrollo profesional

Progreso = módulos completados / 8 × 100 %.

## 13. Plantilla Markdown para documentar proyectos

Crea un `README.md` por proyecto para construir tu portafolio en GitHub.

````markdown
# Nombre del proyecto

## Información general
- Autor:
- Fecha:
- Versión:
- Microcontrolador: ESP32
- Lenguaje: MicroPython
- IDE: Thonny
- Dificultad:

## 1. Objetivo
Descripción del propósito.

## 2. Materiales
| Componente | Cantidad |
|---|---|
| ESP32 | 1 |

## 3. Conexiones
| Componente | GPIO |
|---|---|
| LED | 23 |

## 4. Funcionamiento
Explicación del sistema.

## 5. Código fuente
Archivo principal: main.py

## 6. Pruebas realizadas
- Prueba 1:
- Prueba 2:
- Prueba 3:

## 7. Errores encontrados
Descripción y solución.

## 8. Resultados
Resultados obtenidos.

## 9. Mejoras futuras
Funciones adicionales.

## 10. Conclusión
Conocimientos adquiridos.
````

## 14. Biblioteca de recursos oficiales

| Recurso | Enlace |
|---|---|
| MicroPython | https://docs.micropython.org/ |
| Guía ESP32 | https://docs.micropython.org/en/latest/esp32/quickref.html |
| Espressif | https://docs.espressif.com/ |
| Código MicroPython | https://github.com/micropython/micropython |
| Thonny | https://thonny.org/ |
| Wokwi | https://wokwi.com/ |
| MDN | https://developer.mozilla.org/es/ |
| Git | https://git-scm.com/book/es/v2 |
| MQTT | https://mqtt.org/ |
| Node-RED | https://nodered.org/ |

Consulta la documentación correspondiente a tu versión de firmware.

## 15. Glosario técnico inglés-español

| Inglés | Español |
|---|---|
| Embedded system | Sistema embebido |
| Microcontroller | Microcontrolador |
| Firmware | Software integrado |
| Input | Entrada |
| Output | Salida |
| Duty cycle | Ciclo de trabajo |
| Interrupt | Interrupción |
| Clock | Reloj |
| Debugging | Depuración |
| Pull-up | Resistencia de polarización positiva |
| Pull-down | Resistencia de polarización negativa |
| Ground | Tierra o referencia eléctrica |
| Breadboard | Protoboard |
| Datasheet | Hoja de datos |
| Pinout | Distribución de pines |
| Socket | Interfaz de comunicación |
| Access point | Punto de acceso |
| Deep sleep | Suspensión profunda |
| Watchdog | Temporizador de vigilancia |
| Gateway | Puerta de enlace |
| PCB | Placa de circuito impreso |

## 16. Recomendaciones finales

1. No copies código sin comprender cada instrucción.
2. Domina los fundamentos antes de avanzar.
3. Documenta todos tus proyectos.
4. Aprende a usar el multímetro y consultar hojas de datos.
5. Intenta solucionar los errores antes de buscar una solución completa.

Primero domina GPIO, sensores, funciones, temporización y comunicaciones; después aborda IA y servidores complejos. Las 24 semanas proporcionan una base sólida, no sustituyen la experiencia profesional ni las pruebas en hardware real.

**Formación:** ESP32 Academy.  
**Lenguaje:** MicroPython.  
**Entorno:** Thonny.  
**Meta:** desarrollar tus propios dispositivos electrónicos de manera independiente.