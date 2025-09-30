# Bitácora del Proyecto – Investigación

En esta primera etapa nos enfocamos en investigar las distintas alternativas para conectar **Alexa con Home Assistant (HA)** y lograr la integración con nuestros sensores IoT.  

Primero analizamos el uso de **Mosquitto MQTT en Home Assistant** junto con una **Skill personalizada de Alexa** creada en la consola de Amazon. La idea es que la Skill funcione como un puente entre Alexa y HA, permitiendo exponer sensores como temperatura y humedad. Esta opción es muy flexible y gratuita, aunque requiere más configuración inicial y la creación de la Skill por nuestra parte.  

En paralelo investigamos las diferentes formas de correr Home Assistant:  

- **En computadora local**: ofrece latencia muy baja, no depende de internet y mejora la privacidad. También permite una integración sencilla con dispositivos IoT en la red local usando MQTT. Sin embargo, obliga a mantener la máquina encendida todo el tiempo y, si queremos acceso remoto, hay que exponer el servicio a internet.  
- **En la nube**: facilita la disponibilidad y el acceso remoto, además de integrarse de manera natural con AWS Lambda y Alexa Skill. Por otro lado, implica mayor latencia, menos privacidad, más costos y posibles riesgos de seguridad.  

Dentro de la opción local, revisamos distintos mecanismos para **exponer HA a internet de forma segura**, como DuckDNS con Let’s Encrypt, Cloudflare Tunnel o Ngrok. En este esquema, la Lambda se comunica vía HTTPS con el dominio público, que redirige al HA local. Para la seguridad, consideramos el uso de tokens largos o autenticación OAuth.  

Finalmente, exploramos una alternativa basada en **DynamoDB como intermediario**. En este enfoque, HA escribe en DynamoDB los valores de temperatura junto con fecha y hora, y luego la Lambda accede directamente a la base de datos. Esto reduce la latencia en consultas tipo *pull* (ejemplo: “¿cuál es la temperatura?”), ya que no necesita esperar la respuesta en tiempo real de HA. Sin embargo, este método no es adecuado para acciones *push* (como encender un dispositivo), ya que DynamoDB no puede enviar comandos a HA. La ventaja es que reduce el tiempo de ejecución de la Lambda, aunque el costo se traslada a DynamoDB.  

En conclusión, logramos una visión comparativa de las distintas alternativas, entendiendo mejor las ventajas y limitaciones de cada enfoque antes de definir la arquitectura final.  
