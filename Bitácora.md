# Investigación

En esta primera etapa nos enfocamos en investigar las distintas alternativas para conectar **Alexa con Home Assistant (HA)** y lograr la integración con nuestros DHT11.  

Primero analizamos el uso de **Mosquitto MQTT en Home Assistant** junto con una **Skill personalizada de Alexa** creada en la consola de Amazon. La idea es que la Skill funcione como un puente entre Alexa y HA, permitiendo exponer sensores como temperatura y humedad. Esta opción es muy flexible y gratuita, aunque requiere más configuración inicial y la creación de la Skill por nuestra parte.  

En paralelo investigamos las diferentes formas de correr Home Assistant:  

- **En computadora local**: ofrece latencia muy baja, no depende de internet y mejora la privacidad. También permite una integración sencilla con dispositivos IoT en la red local usando MQTT. Sin embargo, obliga a mantener la máquina encendida todo el tiempo y, si queremos acceso remoto, hay que exponer el servicio a internet.  
- **En la nube**: facilita la disponibilidad y el acceso remoto, además de integrarse de manera natural con AWS Lambda y Alexa Skill. Por otro lado, implica mayor latencia, menos privacidad, más costos y posibles riesgos de seguridad.  

Dentro de la opción local, revisamos distintos mecanismos para **exponer HA a internet de forma segura**, como DuckDNS con Let’s Encrypt, Cloudflare Tunnel o Ngrok. En este esquema, la Lambda se comunica vía HTTPS con el dominio público, que redirige al HA local. Para la seguridad, consideramos el uso de tokens largos o autenticación OAuth.  

También analizamos usar DynamoDB como intermediario, donde HA guarda los datos y la Lambda los consulta directamente. Esto mejora las lecturas tipo pull al reducir la latencia y el tiempo de ejecución de la Lambda, aunque no sirve para acciones push y aumenta los costos en DynamoDB.


# Creación del contenedor Docker con Home Assistant

Para poner en marcha Home Assistant, configuramos un contenedor utilizando Docker Compose. Definimos un servicio llamado `homeassistant`, basado en la imagen oficial de Home Assistant en su versión estable. En el archivo incluimos la configuración básica: el puerto 8123 para acceder desde el navegador, el volumen `./config` para guardar la configuración localmente y la zona horaria correspondiente. También creamos una red dedicada llamada `ha-network` para facilitar la integración con otros servicios en el futuro.

El archivo `docker-compose.yml` quedó de la siguiente manera:

```yaml
services:
  homeassistant:
    container_name: homeassistant
    image: ghcr.io/home-assistant/home-assistant:stable
    restart: unless-stopped
    privileged: true
    environment:
      - TZ=America/Argentina/Buenos_Aires
    volumes:
      - ./config:/config
    networks:
      - ha-network
    ports:
      - "8123:8123"

networks:
  ha-network:
    driver: bridge
```
Una vez creado el archivo, levantamos el contenedor con el comando:
```
docker compose up -d
```

# Intento de creación de túnel con Cloudflared (Fallido)

Probamos en primer lugar con **Cloudflared** como opción para exponer Home Assistant a internet. Descargamos el binario desde la documentación oficial y ejecutamos el comando de login. En paralelo nos creamos una cuenta en DuckDNS y registramos el dominio `g2-alexa.duckdns.org`. Con ese dominio intentamos configurarlo en Cloudflare, pero descubrimos que no era posible ya que Cloudflare necesita ser el dueño directo del dominio y DuckDNS no permite transferirlo.  

A pesar de eso seguimos probando. Ejecutamos el comando para crear un túnel directo hacia Home Assistant y logramos obtener una URL efímera de acceso. Luego utilizamos el comando de creación de túnel con nombre propio y se generaron las credenciales, que quedaron guardadas en el directorio de usuario de Windows. Esos archivos los movimos a la carpeta de configuración de Cloudflare y agregamos un `config.yml`. Allí se configuró el `credentials-file`, que depende de cómo se monta la carpeta en el contenedor Docker. Con todo esto levantamos el contenedor de Cloudflared y revisamos los logs para validar el estado del túnel.  

Como Cloudflared no ofrece consola para hacer pruebas, creamos un contenedor de debug dentro de la misma red de Docker. De esa manera pudimos comprobar que el contenedor de Home Assistant respondía al ping interno. Sin embargo, el túnel seguía sin funcionar correctamente desde afuera. Probamos cambiar la configuración para usar un comando más simple (`tunnel --url http://homeassistant:8123`) que genera una URL aleatoria en cada inicio. Si bien los logs mostraban esa URL, el acceso externo continuaba sin funcionar. Finalmente descartamos esta solución, ya que no logramos hacerlo funcionar con Cloudflared.  

---

## Creación del túnel con Ngrok

Al no obtener resultados con Cloudflared, optamos por probar con **Ngrok**. Nos creamos una cuenta, copiamos el `AUTH token` desde el panel de usuario y lo configuramos en un archivo `ngrok.yml`. Después levantamos el contenedor con Docker y accedimos a la interfaz de Ngrok en `http://localhost:4040/`.  
```yaml
ngrok:
    container_name: ngrok
    image: ngrok/ngrok:latest
    restart: unless-stopped
    command: start --all --config /etc/ngrok/ngrok.yml --log stdout
    volumes:
      - ./ngrok/ngrok.yml:/etc/ngrok/ngrok.yml
    networks:
      - ha-network
    depends_on:
      - homeassistant
    ports:
      - "4040:4040"  # Dashboard web de ngrok
```

Con esta solución finalmente logramos establecer un túnel funcional hacia Home Assistant.  

---

## Levantar el servicio ESPHome

### Intento local (fallido)

Intentamos instalar ESPHome directamente en la computadora (`pip install esphome`) pero no funcionó por problemas de dependencias y configuración, por lo que descartamos el intento local.

<img width="512" height="123" alt="unnamed" src="https://github.com/user-attachments/assets/561cb9eb-ebc7-4f79-8734-0ce70fc64632" />


### Intento con Docker (exitoso)

Para evitar dependencias levantamos ESPHome en Docker. Creamos una carpeta `espHome` con un `docker-compose.yml` y un `esp.yaml`, y ejecutamos `docker compose up -d` (tener Docker Desktop abierto en Windows). 

<img width="512" height="126" alt="unnamed" src="https://github.com/user-attachments/assets/3df72c2d-7b17-4d43-b581-0d6100db1d37" />


Accedimos a la interfaz en `http://localhost:6052/`.


Hubo un obstáculo con la comunicación serie: la línea `devices: - "/dev/ttyUSB0:/dev/ttyUSB0"` no resultó fiable en todos los casos. La solución fue usar **web.esphome.io → "Prepare for the first use"** para cargar una versión mínima en el ESP32 y configurar las credenciales Wi-Fi; así las actualizaciones posteriores se hicieron por Wi-Fi sin necesitar el puerto serie. Tras esa preparación inicial eliminamos la línea `devices:` del `docker-compose` y utilizamos la opción *wirelessly* desde la interfaz web para enviar la configuración.

La compilación fue lenta y en un primer intento falló (usar `docker compose logs -f esphome` ayuda a seguir el proceso). Después de repetir el flujo con la preparación inicial, el ESP apareció con su IP en los logs. Con esa IP lo integramos en Home Assistant vía **Configuración → Integraciones → ESPHome** y añadimos el dispositivo. Finalmente creamos un perfil en la interfaz de ESPHome con el nombre que figuraba en los logs y guardamos su configuración en un archivo `.yaml` para futuras actualizaciones.


# Creacion de Skill de prueba de Alexa vinculada con Home Assistant


Se comenzó el proceso creando una **Alexa Smart Home Skill** desde la consola de desarrolladores de Amazon.  
Se utilizó la misma cuenta de Amazon vinculada a los dispositivos Alexa y la aplicación móvil.  

1. En la consola de Alexa Developer se seleccionó **Create Skill**, definiendo un nombre y el idioma por defecto.  
2. Se eligió la opción **Smart Home** con la provisión manual y se generó el esqueleto de la Skill.  
3. Se verificó que la versión de payload fuera **v3**, y se tomó nota del **Skill ID**.  

---

## Creación de la función Lambda en AWS

El siguiente paso fue generar una **función Lambda en AWS**, que actúe como puente entre la Skill de Alexa y Home Assistant.

- Se inició sesión en la consola de AWS (con opción al plan gratuito de 12 meses).  
- Se creó un **IAM Role** con permisos de **AWSLambdaBasicExecutionRole**.  
- Se definió un nombre de rol, por ejemplo: `AWSLambdaBasicExecutionRole-SmartHome`.  

Luego se creó la función Lambda:

1. Desde el apartado **Lambda** en la consola de AWS, se seleccionó **Author from scratch**, asignando nombre a la función.  
2. Se eligió **Python 3.x** como runtime.  
3. Se vinculó el rol IAM creado previamente.  
4. Se agregó el disparador de tipo **Alexa Smart Home**, ingresando el **Skill ID**.  
5. Se reemplazó el código de ejemplo en `lambda_function.py` por el disponible en el gist de referencia (modificado para soporte de modo proactivo).  
6. Se configuraron **variables de entorno**, entre ellas:  

   - (requerido) `BASE_URL = [URL de Home Assistant accesible desde Internet]`  
   - (opcional) `NOT_VERIFY_SSL = True`  
   - (opcional) `DEBUG = True`  
   - (opcional, no recomendado) `LONG_LIVED_ACCESS_TOKEN = [token generado en Home Assistant]`  

7. Se guardaron los cambios y se copió el **ARN de la función Lambda** para utilizarlo en la configuración posterior.  

---

## Pruebas de la función Lambda

Para probar la integración se configuró Home Assistant editando el archivo `configuration.yaml` con lo mínimo necesario:

```yaml
alexa:  
  smart_home:  
``` 

Una vez reiniciado Home Assistant, en la consola de AWS Lambda se creó un evento de prueba con el siguiente JSON:

```json 
{  
  "directive": {  
    "header": {  
      "namespace": "Alexa.Discovery",  
      "name": "Discover",  
      "payloadVersion": "3",  
      "messageId": "1bd5d003-31b9-476f-ad03-71d471922820"  
    },  
    "payload": {  
      "scope": {  
        "type": "BearerToken"  
      }  
    }  
  }  
}  
```

Con esta prueba se validó la comunicación.  
En caso de no configurar token o debug, la respuesta fue **INVALID_AUTHORIZATION_CREDENTIAL**.  
Al establecer el `LONG_LIVED_ACCESS_TOKEN` y activar `DEBUG`, la prueba devolvió correctamente la lista de dispositivos. 🎉  

---

## Configuración del Endpoint en Alexa Developer

En la consola de Alexa Developer se ingresó el **ARN de la función Lambda** en el apartado de **Smart Home service endpoint**.  

---

## Vinculación de cuentas (Account Linking)

Para asegurar que solo solicitudes autenticadas tengan acceso a los dispositivos:  

1. En Alexa Developer se accedió a **ACCOUNT LINKING**.  
2. Se configuraron los URIs de autorización y token con la URL pública de Home Assistant:  
   - `Authorization URI: https://[HOME_ASSISTANT_URL]/auth/authorize`  
   - `Access Token URI: https://[HOME_ASSISTANT_URL]/auth/token`  
3. Se utilizó un **certificado SSL válido** (ej. Let’s Encrypt).  
4. Se definió el **Client ID** según región (ejemplo: `https://pitangui.amazon.com/` para US/BR).  
5. Se estableció el **Client Secret** con un valor arbitrario.  
6. Se seleccionó como esquema de autenticación **Credentials in request body**.  

Se guardaron los cambios y quedó configurado el enlace.  

---

## Prueba final en la aplicación Alexa

1. Desde la app Alexa: **Más → Skills & Games → Your Skills → Dev**.  
2. Se seleccionó la skill creada y se habilitó.  
3. Se completó el login en Home Assistant.  
4. Alexa comenzó la **detección automática de dispositivos**. En caso contrario, se utilizó el comando **“Alexa, Discover Devices”**.  

Finalmente, se logró el objetivo:  
> “Alexa, turn on bedroom light” 🎉  

---  

---

# Prueba adicion de ESP8266 27/10

Se crea el docker que contiene Home Assistant de la forma vista anteriormente

Creamos usuario: axel 

A traves de la pagina ESPHome, conectamos la esp a mi red WIFI para poder actualizarla a traves de OTA desde el Home Assistant.
Guardamos la IP de la ESP


Agregamos al  contenedor la imagen de ESPHome, para poder actualizar firmware desde ahi, ya que no podemos integrar ESPHome como Add-On con está version de Home Assistant.

```yaml
services:
  homeassistant:
    container_name: homeassistant
    image: ghcr.io/home-assistant/home-assistant:stable
    restart: unless-stopped
    privileged: true
    environment:
      - TZ=America/Argentina/Buenos_Aires
    volumes:
      - ./config:/config
    networks:
      - ha-network
    ports:
      - "8123:8123"


  esphome:
    container_name: esphome
    image: ghcr.io/esphome/esphome:latest
    restart: unless-stopped
    environment:
      - TZ=America/Argentina/Buenos_Aires
    volumes:
      - ./esphome:/config
    networks:
      - ha-network
    ports:
      - "6052:6052"


networks:
  ha-network:
    driver: bridge
```



Dentro del contenedor ESPHome, creamos un dispositivo con un nombre X, elegimos el tipo de placa esp8266 y le damos a skip.
 
cuando se cree el dispositivo le damos a edit para modificar el .yaml y seteamos la IP seteada a nuestra ESP8266 con use_adress
```yaml
esphome:
  name: esp8266
  friendly_name: esp8266


esp8266:
  board: esp01_1m


# Enable logging
logger:


# Enable Home Assistant API
api:
  encryption:
    key: "gm/QHtZeSA8Z3OT9eWhi3LohiDFXzwP2yxF0J2CT5HY="


ota:
  - platform: esphome
    password: "5a2abd42297fa050436129548d5b6309"


wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  use_address: "192.168.100.31"
  # Enable fallback hotspot (captive portal) in case wifi connection fails
  ap:
    ssid: "Esp8266 Fallback Hotspot"
    password: "3OS1knnHtequ"


captive_portal:
```

finalmente con está configuracion, presionamos install-> wirelessly y se subira el codigo a nuestra ESP desde ESPHome.

Finalmente probamos crear un tunel con ngrok. Nos creamos una cuenta y agregamos el servicio de ngrok al docker compose

```yaml
ngrok:
    container_name: ngrok
    image: ngrok/ngrok:latest
    restart: unless-stopped
    depends_on:
      - homeassistant
    networks:
      - ha-network
    environment:
      - NGROK_AUTHTOKEN=
    ports:
      - "4040:4040"
    command: http homeassistant:8123 --log=stdout --host-header=rewrite
```
vemos los logs con docker logs ngrok e ingresamos al url indicado, viendo que finalmente el tunel fue creado con exito.

**Se logró integrar una esp8266mod de la misma manera que la ESP32 brindada por la catedra**

# Prototipo
Se compraron los componentes faltantes, capacitores, bornera, placa experimental, AMS1117 y resistencias. Sin embargo no conseguimos en AMS1117 con el modulo listo, sino que se consiguio solo el componente. Debido a este imprevisto, y luego de un nuevo proceso de investigacion sobre el funcionamiento del regular de tension, concluimos que tendremos que comprar ciertas resistencias especificas para conseguir la tension de salida deseada. A continuacion se muestra un diagrama de conexinos para lograr los 3.3V. R1= 240 ohm R2=390 ohm
<img width="516" height="295" alt="image" src="https://github.com/user-attachments/assets/7c10e9df-a113-4870-9507-c5f955e82674" />

Prototipo terminado!

<img width="373" height="437" alt="image" src="https://github.com/user-attachments/assets/053528f8-c991-49d4-8267-109999c7eab8" />

# Prueba MQTT

Para utilizar MQTT, agregamos un contenedor que contenga MQTT:
```yml
 mqtt:
    container_name: mqtt
    image: eclipse-mosquitto:latest
    restart: unless-stopped
    networks:
      - ha-network
    ports:
      - "1883:1883"
      - "9001:9001"
    volumes:
      - ./mosquitto/config:/mosquitto/config
      - ./mosquitto/data:/mosquitto/data
      - ./mosquitto/log:/mosquitto/log
```
en la carpeta mosquitto/config agregamos el archivo mosquitto.conf y configuramos el puerto:
listener 1883
allow_anonymous true

Nos dirigimos a home assistant y nos agregamos la integracion MQTT.
Añadimos el broker MQTT el cual la IP es la IP de la red WiFi del host y el puerto 1883.
Con esto nos conectamos exitosamente al broker en espera de los mensajes de la ESP.

En la ESP agregamos:
```yaml
mqtt:
  broker: !secret mqtt_broker_ip
  port: !secret mqtt_port
  topic_prefix: dht_mqtt
  discovery: true
  discovery_prefix: homeassistant
```
y en la parte de configuracion del dht agregamos los topicos:
```yaml
sensor:
  - platform: dht
    pin: D5          
    model: DHT11
    temperature:
      name: "Temperatura DHT11"
      id: dht_temp
      accuracy_decimals: 1
    humidity:
      name: "Humedad DHT11"
      id: dht_hum
      accuracy_decimals: 1
    update_interval: 10s
```

subimos el codigo a la ESP a traves de OTA (Wireless) y al iniciar la ESP observamos que en nuestra pantalla principal del HA se observan las medidas de temp y hum.

<img width="1346" height="576" alt="image" src="https://github.com/user-attachments/assets/912e2964-a29e-4af4-a919-f65125ae0845" />


Ejecutamos docker exec -it mqtt mosquitto_sub -h localhost -p 1883 -t "#" -v para ver los mensajes recibidos en el broker y observamos como efectivamente se reciben los mensajes de la ESP:
 
<img width="773" height="150" alt="image" src="https://github.com/user-attachments/assets/25027c30-ae8c-4559-bed6-501c1051c2b6" />







