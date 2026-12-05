# Configuración del canal de ThingSpeak

## 1. Descripción general

ThingSpeak se utiliza como plataforma en la nube para recibir, almacenar y visualizar información seleccionada del sistema de monitoreo de plantas.

Home Assistant transmite cada minuto las mediciones de los sensores, datos meteorológicos de Met.no obtenidos mediante Home Assistant, e información del sistema mediante solicitudes HTTP POST. Los valores recibidos se almacenan en los campos correspondientes del canal de ThingSpeak.

## 2. Información del canal

- **Nombre del canal:** Home Assistant Plant

- **Channel ID:** 3610693
- **Visibilidad del canal:** Privado
- **Descripción:** parcial final comunicaciones modernas HA+ESPHome+OpenPlantbook
- **Método de comunicación:** HTTP POST

## 3. Campos configurados en el canal

El canal contiene ocho campos que corresponden a las variables transmitidas desde Home Assistant.

| Campo de ThingSpeak | Variable de Home Assistant | Descripción |
|---|---|---|
| Field 1 | `temp` | Temperatura del aire medida por el sensor DHT20 |
| Field 2 | `hum` | Humedad relativa medida por el sensor DHT20 |
| Field 3 | `light` | Iluminancia medida por el sensor LDR, expresada en lux |
| Field 4 | `weather` | Indice UV obtenido de Met.no mediante Home Assistant |
| Field 5 | `sun` | Elevación del sol obtenida de la entidad `sun.sun` |
| Field 6 | `binlight` | Estado del LED rojo: 1 = encendido, 0 = apagado |
| Field 7 | `servo` | Valor actual de control del servo |
| Field 8 | `outtemp` | Temperatura exterior obtenida de Met.no mediante Home Assistant |

Adicionalmente, se transmite un parámetro `status`, independiente de los ocho campos numerados. Este contiene el estado de conexión del ESP32 y el estado actual de la entidad meteorológica, por ejemplo, `cloudy` o `rainy`.

## 4. Ejemplo de payload HTTP POST

Home Assistant envía los valores mediante la siguiente estructura de parámetros:

```text
field1={{ temp }}&
field2={{ hum }}&
field3={{ light }}&
field4={{ weather }}&
field5={{ sun }}&
field6={{ binlight }}&
field7={{ servo }}&
field8={{ outtemp }}&
status={{ status }}
```

### Prueba de envío con datos ficticios
![Prueba de envío con payload ficticio](screenshots/dummy_payload2.png)

![Respuesta de ThingSpeak al payload ficticio](screenshots/dummy_payload1.png)


### Correspondencia entre variables y campos

Por ejemplo:

- `temp = 1000` se transmite como `field1=1000`.
- `hum = 1000` se transmite como `field2=1000`.
- `light = 1000` se transmite como `field3=1000`.
- `weather = 1000` se transmite como `field4=1000`.
- `sun = 1000` se transmite como `field5=1000`.
- `binlight = 1000` se transmite como `field6=1000`.
- `servo = 1000` se transmite como `field7=1000`.
- `outtemp = 1000` se transmite como `field8=1000`.

Se utilizó el valor `1000` en todos los campos para que los registros de esta prueba fueran fácilmente identificables en el historial de ThingSpeak. Estos valores son ficticios y se enviaron de forma intencional para comprobar que el endpoint recibe el payload y almacena los campos correspondientes. **No representan mediciones reales de los sensores.**

Estas dos capturas documentan una prueba controlada del formato del payload y la respuesta de ThingSpeak. Las capturas de visualización e historial que muestran valores procedentes de las entidades de Home Assistant corresponden a la transmisión de datos del sistema. Esta distinción permite evaluar por separado la prueba del mecanismo HTTP POST y el funcionamiento de la integración con los sensores.

## 5. Configuración de la solicitud HTTP POST

La solicitud HTTP POST se configura en el archivo `HOME_ASSISTANT/rest_command.yaml`.

Sus parámetros son:

- **Endpoint:** `https://api.thingspeak.com/update`
- **Método HTTP:** POST
- **Tipo de contenido:** `application/x-www-form-urlencoded`
- **Autenticación:** clave API de escritura de ThingSpeak.

La clave API de escritura se almacena como un secreto de Home Assistant y se referencia mediante `!secret thingspeak_write_api_key`. Por motivos de seguridad, no se incluye en esta documentación.

La transmisión periódica se inicia mediante la automatización `Send data to ThingSpeak`, definida en `HOME_ASSISTANT/automations.yaml`, que se ejecuta cada minuto cuando las entidades principales de los sensores están disponibles.

## 6. Evidencias

Las siguientes capturas documentan la configuración y el funcionamiento del canal de ThingSpeak:

| Captura | Descripción |
|---|---|
| `01_channel_configuration_public_view.png` | La pestaña de información pública del canal |
| `01_channel_configuration_settings.png`                               | La configuración principal del canal                                |
| `01_channel_configuration_sharing.png` | La configuración del estado de uso compartido del canal |
| `02_channel_fields.png` | Definición de los ocho campos del canal |
| `03_data_visualization.png` | Gráficas de los datos recibidos |
| `04_data_history.png` | Registros históricos y marcas temporales |

Todas las capturas se encuentran en el directorio `THINGSPEAK/screenshots/` de este repositorio.


