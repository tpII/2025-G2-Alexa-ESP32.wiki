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