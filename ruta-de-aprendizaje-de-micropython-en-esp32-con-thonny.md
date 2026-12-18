# Ruta de aprendizaje de MicroPython en ESP32 con Thonny

## Conclusión primero

Si solo tienes un ESP32 y Thonny, la ruta más eficiente es: **primero dominar la instalación de firmware y la depuración REPL, luego avanzar en el orden de "GPIO → PWM/ADC → sensores → Wi-Fi → proyectos integrales"**. No necesitas aprender Python completo primero; MicroPython solo usa un subconjunto de Python, suficiente para controlar hardware. A continuación se presenta una ruta de 6 etapas y una lista de proyectos clasificados por dificultad, todos factibles en Thonny.

---

## I. Ruta de aprendizaje (6 etapas)

### Etapa 0: Instalación de entorno y firmware (1–2 días)

**Objetivo**: Que Thonny pueda conectarse al ESP32 y ver el prompt `>>>`.

Pasos clave:

1. Descargar el firmware estable de MicroPython para ESP32 desde el sitio oficial de MicroPython (archivo `.bin`).
2. En Thonny: `Run → Configure interpreter → MicroPython (ESP32)`, seleccionar el puerto serie.
3. Si el firmware no está instalado, usar la función integrada de Thonny "Install or update MicroPython" para flashear; si falla, usar `esptool.py` para borrar y escribir manualmente.
4. Después de flashear, presionar Reset, el Shell de Thonny debería mostrar `>>>`.

**Criterio de éxito**: Ingresar `1+1` en REPL y obtener `2`.

> Nota: Algunas placas ESP32 necesitan mantener presionado el botón BOOT y luego presionar RESET para entrar en modo de descarga; consulta la documentación de tu placa.

### Etapa 1: GPIO básico (3–5 días)

**Objetivo**: Controlar LEDs, leer botones.

Conceptos centrales: `machine.Pin`, `Pin.OUT`, `Pin.IN`, `Pin.PULL_UP`, `time.sleep()`.

Proyectos de práctica:

- Parpadeo de LED (Hello World)
- LED controlado por botón
- Dos LEDs alternando

**Criterio de éxito**: Poder escribir independientemente un programa de parpadeo LED sin consultar ejemplos.

### Etapa 2: PWM y entrada analógica (3–5 días)

**Objetivo**: Controlar brillo de LED, leer valores analógicos.

Conceptos centrales: `machine.PWM`, `machine.ADC`.

Proyectos de práctica:

- LED con atenuación gradual (fade)
- Lectura de valor de potenciómetro y impresión en REPL
- Control de brillo de LED mediante potenciómetro

**Criterio de éxito**: Entender la diferencia entre PWM y salida digital, y poder leer valores ADC.

### Etapa 3: Sensores comunes (1 semana)

**Objetivo**: Leer temperatura, humedad, distancia, luz y otros datos.

Sensores recomendados para empezar:

- DHT11/DHT22 (temperatura y humedad)
- HC-SR04 (ultrasonido para distancia)
- LDR (fotorresistencia para luz)

**Criterio de éxito**: Leer datos del sensor y mostrarlos en REPL o en pantalla OLED.

### Etapa 4: Pantalla y comunicación I2C/SPI (1 semana)

**Objetivo**: Mostrar datos en pantalla OLED, entender el bus I2C.

Conceptos centrales: `machine.I2C`, `machine.SPI`, pantalla SSD1306.

Proyectos de práctica:

- Pantalla OLED mostrando texto
- Pantalla OLED mostrando valores de sensores
- Pantalla OLED mostrando animaciones simples

**Criterio de éxito**: Poder mostrar independientemente datos de sensores en OLED.

### Etapa 5: Wi-Fi y IoT (1–2 semanas)

**Objetivo**: Conectar el ESP32 a la red, hacer servidor web, enviar datos.

Conceptos centrales: `network.WLAN`, `socket`, HTTP simple, MQTT.

Proyectos de práctica:

- Conectar a Wi-Fi e imprimir dirección IP
- Servidor web simple: controlar LED con navegador
- Publicar datos de sensores a MQTT

**Criterio de éxito**: Controlar remotamente un LED desde el navegador del móvil o computadora.

### Etapa 6: Proyecto integral y optimización (continuo)

**Objetivo**: Integrar sensores, pantalla, Wi-Fi y control en un sistema completo.

Proyectos de práctica:

- Estación meteorológica (DHT + OLED + servidor web)
- Sistema de riego automático (sensor de humedad del suelo + relé + bomba)
- Sistema de medición de distancia (HC-SR04 + OLED)

**Criterio de éxito**: El proyecto puede ejecutarse de forma estable durante más de 24 horas sin reinicios ni bloqueos.

---

## II. Lista de proyectos (ordenados por dificultad)

### Nivel principiante (solo GPIO + tiempo)

| Proyecto | Hardware | Puntos de conocimiento |
|---|---|---|
| Parpadeo de LED | 1 LED + resistencia | `Pin.OUT`, `sleep` |
| Botón controla LED | Botón + LED | `Pin.IN`, `PULL_UP` |
| Dos LEDs alternando | 2 LEDs | Control de múltiples pines |
| LED con atenuación PWM | 1 LED | `PWM`, `duty` |
| Lectura de potenciómetro | Potenciómetro | `ADC` |

### Nivel intermedio (sensores + pantalla)

| Proyecto | Hardware | Puntos de conocimiento |
|---|---|---|
| Lectura de temperatura y humedad | DHT11/DHT22 | Protocolo de sensor único |
| Medición de distancia ultrasónica | HC-SR04 | Medición de tiempo, cálculo de distancia |
| Pantalla OLED mostrando texto | SSD1306 | I2C, biblioteca de pantalla |
| Estación meteorológica (versión básica) | DHT + OLED | Integración de múltiples sensores |
| Luz automática | LDR + LED | Control analógico + lógica |

### Nivel avanzado (Wi-Fi + IoT)

| Proyecto | Hardware | Puntos de conocimiento |
|---|---|---|
| Conexión Wi-Fi e impresión de IP | Solo ESP32 | `network.WLAN` |
| Servidor web controlando LED | ESP32 + LED | Socket, HTTP |
| Cliente MQTT publicando datos | ESP32 + sensor | MQTT, suscripción/publicación |
| Estación meteorológica (versión web) | DHT + OLED + Wi-Fi | Integración completa |
| Sistema de riego automático | Sensor de humedad + relé + bomba | Control de actuador + lógica |
| Sistema de alarma por distancia | HC-SR04 + buzzer + OLED | Umbral + alarma |

### Nivel de exploración (proyectos opcionales)

| Proyecto | Hardware | Puntos de conocimiento |
|---|---|---|
| Control de tira LED NeoPixel | WS2812 | Protocolo de un solo cable, PWM de precisión |
| Lectura de tarjeta RFID | RC522 | SPI, protocolo RFID |
| Teclado musical | Buzzer + botones | Frecuencia PWM, mapeo de teclas |
| Modo Deep Sleep | Solo ESP32 | Gestión de energía, activación por temporizador |
| Adquisición de datos de giroscopio | Módulo IMU | I2C/UART, fusión de sensores |

---

## III. Consejos prácticos para usar Thonny

1. **REPL es tu mejor herramienta de depuración**: No necesitas escribir un programa completo cada vez; ingresa comandos línea por línea en Shell y observa los resultados inmediatamente.
2. **Guardar como `main.py`**: Si guardas el programa en el ESP32 como `main.py`, se ejecutará automáticamente al arrancar; durante la depuración usa `Ctrl+C` para interrumpir.
3. **Gestión de paquetes**: Thonny tiene "Manage packages", puedes instalar bibliotecas de terceros directamente en el directorio `/lib` del ESP32 (como `ssd1306`, `dht`).
4. **No nombres tus archivos como `machine.py`, `time.py`, `dht.py`**: Esto sobrescribirá los módulos integrados del firmware y causará errores.
5. **Si la conexión falla**: Verifica que el puerto serie sea correcto, que el firmware esté flasheado, que el cable USB tenga función de datos (no solo carga), y que el botón BOOT/RESET de la placa te permita entrar en modo de descarga.

---

**Resumen de la ruta**: Etapa 0 → Etapa 1 → Etapa 2 → Etapa 3 → Etapa 4 → Etapa 5 → Etapa 6. Cada etapa requiere escribir al menos 2–3 programas pequeños de forma independiente antes de avanzar. La lista de proyectos puede usarse como banco de práctica, eligiendo uno de cada nivel para completar. Si encuentras problemas, prioriza revisar el REPL y la documentación oficial de MicroPython para ESP32.