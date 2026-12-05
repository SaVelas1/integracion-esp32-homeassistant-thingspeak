# Sistema IoT de Monitoreo y Automatización de Plantas
### ESP32 + ESPHome + Home Assistant + OpenPlantbook + ThingSpeak

## 1. Descripción general del proyecto

Este proyecto implementa un sistema IoT de monitoreo y automatización para plantas. Su objetivo es supervisar las condiciones ambientales del entorno de una planta y ejecutar acciones automáticas cuando dichas condiciones se encuentran fuera de los rangos establecidos para su crecimiento.

El sistema utiliza un ESP32 con ESPHome para adquirir mediciones ambientales mediante sensores. Home Assistant recibe y gestiona esta información, utilizando OpenPlantbook y la integración de plantas de Olen para evaluar las condiciones ambientales de acuerdo con los parámetros específicos de la planta.

Para este proyecto se creó una planta ficticia (*Potatum Maximum*) en OpenPlantbook, a la cual se le asígnaron parámetros ambientales personalizados.

A partir de estos parámetros, Home Assistant puede controlar componentes físicos conectados al ESP32. Un servo responde a las condiciones de iluminación, mientras que un LED rojo funciona como indicador visual cuando la humedad del aire supera el rango establecido para la planta.

Adicionalmente, Home Assistant envía periódicamente mediciones e información del sistema a ThingSpeak mediante solicitudes HTTP POST. 

## 2. Objetivos del proyecto

- Monitorear la temperatura del aire, la humedad relativa y la intensidad lumínica.
- Convertir las lecturas del sensor LDR en un valor aproximado de iluminancia expresado en lux.
- Utilizar OpenPlantbook para definir los requerimientos ambientales de una planta.
- Evaluar las condiciones ambientales mediante la integración de plantas de Olen en Home Assistant.
- Automatizar un servo y un LED rojo según las condiciones ambientales de la planta.
- Transmitir mediciones e información del sistema desde Home Assistant hacia ThingSpeak.
- Almacenar, visualizar y consultar el historial de datos mediante ThingSpeak.

## 3. Arquitectura del sistema

El sistema está compuesto por tres capas principales:

1. **Adquisición de datos y actuación:** Un ESP32 ejecuta ESPHome y se comunica con los sensores y actuadores físicos.
2. **Gestión local y automatización:** Home Assistant, instalado en una Raspberry Pi 4 Compute Module, recibe los datos del ESP32 y ejecuta las automatizaciones. OpenPlantbook y la integración de plantas de Olen proporcionan la información y evaluación de los requerimientos de la planta.
3. **Almacenamiento y visualización en la nube:** Home Assistant transmite información seleccionada hacia ThingSpeak mediante solicitudes HTTP POST.

### Topología del sistema

![Topología del sistema](EVIDENCIAS/06_topologia_sistema.png)

**Flujo de comunicación:**

ESP32 → Wi-Fi → Router dedicado → Ethernet → Raspberry Pi con Home Assistant

Home Assistant → HTTP POST → Internet → ThingSpeak

La Raspberry Pi está conectada al router mediante Ethernet. El router proporciona conectividad de red y acceso a Internet.

## 4. Componentes de hardware

| Componente | Función |
|---|---|
| LilyGO TTGO V1.8 con módulo ESP-WROVER | ESP32 con ESPHome. Como ESPHome no ofrece un objetivo específico para TTGO V1.8, se utiliza el objetivo compatible ESP-WROVER-KIT. |
| Sensor DHT20  | Medición de temperatura y humedad del aire |
| Sensor LDR | Medición de intensidad lumínica, convertida a un valor aproximado en lux |
| Servo SG90 | Actuación física ante cambios en las condiciones de iluminación |
| LED rojo | Indicador de humedad superior al rango establecido |
| Raspberry Pi 4 Compute Module | Home Assistant OS |
| Router dedicado | Conectividad de red entre los dispositivos y acceso a Internet |

## 5. Software y plataformas utilizadas

### ESPHome

ESPHome se ejecuta en el ESP32 y permite la comunicación entre los componentes físicos y Home Assistant.

Sus funciones principales son:

- Obtener mediciones de temperatura y humedad mediante el sensor DHT20.
- Leer el sensor LDR y convertir su salida en un valor aproximado de iluminancia expresado en lux.
- Exponer el servo como una entidad numérica controlable.
- Exponer el LED rojo como una entidad de tipo luz binaria.
- Informar el estado de conexión y el tiempo de actividad del dispositivo.

### Home Assistant OS

Home Assistant OS está instalado en un Raspberry Pi 4 Compute Module y funciona como plataforma central de gestión del sistema.

El ESP32 se integra mediante la API de ESPHome, lo que permite consultar sus sensores y controlar sus actuadores desde Home Assistant.

### OpenPlantbook e integración de plantas de Olen

OpenPlantbook proporciona información sobre las plantas y sus requerimientos ambientales.

Para esta implementación se creó una planta ficticia en OpenPlantbook y se definieron sus parámetros ambientales.

Se utiliza la integración de plantas desarrollada por Olen, que reemplaza la integración de plantas predeterminada de Home Assistant. Esta integración evalúa las condiciones ambientales con respecto a los parámetros definidos para la planta y genera eventos cuando determinadas condiciones, como la iluminancia o la humedad, superan los rangos aceptables o regresan a ellos.

### ThingSpeak

ThingSpeak se utiliza como plataforma en la nube para recibir, almacenar y visualizar información seleccionada desde Home Assistant.

La transmisión se realiza mediante solicitudes HTTP POST configuradas en Home Assistant.

## 6. Funcionamiento y automatizaciones

### 6.1 Monitoreo ambiental

El ESP32 obtiene periódicamente información de los sensores:

- Temperatura del aire.
- Humedad relativa.
- Intensidad lumínica expresada en lux.

Estas mediciones se publican como entidades de Home Assistant mediante ESPHome.

### 6.2 Control del servo según la iluminación

Los rangos de iluminación aceptables para la planta se definen mediante sus parámetros en OpenPlantbook.

La integración de plantas de Olen evalúa la iluminancia y genera eventos cuando el nivel de luz supera el rango establecido o regresa a un nivel aceptable.

Home Assistant responde a estos eventos:

- **Iluminación demasiado alta:** el servomotor recibe una orden para desplazarse a la posición configurada, simulando así un techo retráctil.
- **Iluminación dentro del rango aceptable:** el servo recibe una orden para regresar a su posición normal.

El servo utilizado es un SG90 conectado al ESP32.

### 6.3 Indicador de humedad

Los requerimientos de humedad de la planta también se definen mediante sus parámetros en OpenPlantbook.

Cuando la humedad supera el rango aceptable, la integración genera un evento de humedad elevada y Home Assistant enciende el LED rojo conectado al ESP32.

Cuando la humedad regresa al rango aceptable, Home Assistant apaga el LED.

De esta manera, el LED funciona como indicador visual de humedad excesiva.

### 6.4 Automatización adicional de temperatura nocturna

La configuración de Home Assistant también incluye una automatización para condiciones de baja temperatura durante la noche.

Si la temperatura permanece por debajo de 15 °C durante 30 minutos y el sistema detecta que es de noche, el servo recibe una orden para desplazarse a una posición configurada, simulando nuevamente el techo retráctil con el propósito de cerrar el refugio de la planta para evitar que su temperatura caiga demasiado.

### 6.5 Transmisión de datos a ThingSpeak

Home Assistant ejecuta periódicamente el comando REST `send_to_thingspeak`.

La automatización se ejecuta cada minuto y verifica que las entidades principales de temperatura, humedad e intensidad lumínica estén disponibles antes de transmitir la información.

Los datos enviados incluyen:

- Temperatura del sensor.
- Humedad.
- Intensidad lumínica.
- Indice UV.
- Elevación del sol.
- Estado del LED.
- Valor del servomotor.
- Temperatura exterior.
- Estado de conexión del ESP32 e información meteorológica.

La correspondencia entre las variables de Home Assistant y los campos de ThingSpeak se documenta en [`THINGSPEAK/channel_configuration.md`](THINGSPEAK/channel_configuration.md).

## 7. Transmisión de datos y seguridad

La solicitud HTTP POST utiliza el siguiente endpoint de ThingSpeak:

`https://api.thingspeak.com/update`

La solicitud se configura en `HOME_ASSISTANT/rest_command.yaml`, mientras que su ejecución periódica se define en `HOME_ASSISTANT/automations.yaml`.

La clave API de escritura de ThingSpeak se almacena por separado como un secreto de Home Assistant y se referencia mediante `!secret`.

**Consideraciones de seguridad:**

- No publicar claves API reales en este repositorio.
- No publicar credenciales de la red Wi-Fi.
- Almacenar las credenciales privadas en `secrets.yaml` o mediante un mecanismo equivalente.
- Utilizar valores de ejemplo o marcadores de posición en los archivos de configuración de referencia.

## 8. Estructura del repositorio

```text
integracion-esp32-homeassistant-thingspeak/
│
├── README.md
│
├── ESPHome/
│   └── main-sensors-ttgo.yaml
│
├── HOME_ASSISTANT/
│   ├── configuration.yaml
│   ├── automations.yaml
│   ├── scripts.yaml
│   └── rest_command.yaml
│
├── THINGSPEAK/
│   ├── channel_configuration.md
│   └── screenshots/
│       ├── 01_channel_configuration_public_view.png
│       ├── 01_channel_configuration_settings.png
│       ├── 01_channel_configuration_sharing.png
│       ├── 02_channel_fields.png
│       ├── 03_data_visualization.png
│       ├── 04_data_history.png
│       ├── dummy_payload1.png
│       └── dummy_payload2.png
│
└── EVIDENCIAS/
    ├── 01_esp32_operacion_config.png
    ├── 01_esp32_operacion_verificacion.png
    ├── 02_home_assistant_entities.png
    ├── 02_home_assistant_entities2.png
    ├── 03_home_assistant_automation.png
    ├── 04_http_post_execution.png
    ├── 05_integracion_completa.png
    ├── 06_topologia_sistema.png
    └── 07_historial_datos_thingspeak.csv
    
```

El archivo `scripts.yaml` se incluye para cumplir con la estructura solicitada en las instrucciones del proyecto. No fue necesario implementar scripts de Home Assistant para esta solución.

## 9. Resultados

La implementación integra adquisición de datos ambientales, evaluación de las condiciones de la planta ficticia, actuación física y transmisión de información a una plataforma en la nube. Las evidencias incluyen la configuración y operación de los componentes, así como pruebas de envío HTTP POST y registros recibidos en ThingSpeak.

El ESP32 proporciona mediciones ambientales a Home Assistant, que evalúa las condiciones de la planta utilizando los parámetros configurados en OpenPlantbook y la integración de plantas de Olen.

El sistema puede responder a condiciones de iluminación excesiva mediante el control del servo y señalar condiciones de humedad elevada mediante el LED rojo.

Además, Home Assistant transmite periódicamente mediciones e información del sistema a ThingSpeak, donde los datos pueden almacenarse, visualizarse y consultarse históricamente.

## 10. Conclusiones

Este proyecto demuestra la integración de un dispositivo IoT basado en ESP32 con Home Assistant y una plataforma de almacenamiento y visualización de datos en la nube.

La utilización de OpenPlantbook y de la integración de plantas de Olen permite fundamentar las automatizaciones en los requerimientos ambientales específicos de una planta, en lugar de depender exclusivamente de umbrales fijos definidos manualmente.

La integración de actuadores físicos permite generar respuestas ante los cambios en las condiciones ambientales, mientras que ThingSpeak amplía las capacidades del sistema mediante el almacenamiento y la visualización histórica de los datos.

La arquitectura implementada combina monitoreo y automatización local con almacenamiento y análisis de información en la nube.

## 11. Navegación del repositorio

- [`ESPHome/`](ESPHome/): configuración del ESP32 y sus sensores.
- [`HOME_ASSISTANT/`](HOME_ASSISTANT/): configuración de Home Assistant, automatizaciones y comando HTTP POST.
- [`THINGSPEAK/`](THINGSPEAK/): documentación del canal de ThingSpeak y capturas de pantalla.
- [`EVIDENCIAS/`](EVIDENCIAS/): capturas que documentan la implementación y el funcionamiento del sistema. Ademas, se ha añadido un csv con los datos capturados todo el dia por ThingSpeak. 
