# Servidor de IA en local con Ollama en Ubuntu Server 26 LTS

En esta guía aprenderemos a ejecutar modelos de inteligencia artificial de forma local mediante **Ollama**, usando **Ubuntu Server 26.04 LTS** en un entorno sin interfaz gráfica.

El sistema se configurará como un servidor dedicado al procesamiento de modelos de IA. Para interactuar con él, nos conectaremos desde otro equipo con Linux a través de la red local.

El objetivo de utilizar Ubuntu Server sin entorno gráfico es reducir el consumo de recursos del sistema y evitar procesos innecesarios, permitiendo que una mayor cantidad de recursos de hardware esté disponible para la ejecución de los modelos de inteligencia artificial.

## Requisitos
- Un equipo con Ubuntu Server instalado y configurado.
- El servicio SSH habilitado en el servidor para permitir conexiones remotas desde otro equipo Linux.
- Ambos equipos conectados a la misma red local, o con conectividad de red entre ellos.

## Hardware usado para esta guía
- Procesador: Core i5 10400
- Memoria RAM: 32 GB DDR4
- Tarjeta gráfica: AMD Radeon RX 6600 con 8GB de VRAM
- Almacenamiento: Unidad NVMe PCIe Gen4 1TB

## Configuración inicial

- Ingresar al sistema mediante SSH desde otro equipo Linux, va a solicitar el usuario y contraseña configurados al momento de instalar Ubuntu Server.

```bash
ssh usuario@ip
```

- Actualizar el sistema.

```bash
sudo apt update
sudo apt upgrade
sudo apt install -y curl zstd htop pciutils
```

- Antes de continuar con la configuración de Ollama, es recomendable comprobar que Ubuntu Server detecta correctamente la tarjeta gráfica instalada, para ello, ejecutamos el siguiente comando:

```bash
lspci | grep -i -E "vga|display"
```

Este comando consulta los dispositivos conectados al bus PCI y filtra aquellos que corresponden a controladores gráficos o dispositivos de visualización.
Si la tarjeta gráfica está correctamente detectada, podemos ver algo similar a lo siguiente:

```bash
03:00.0 VGA compatible controller: Advanced Micro Devices, Inc. [AMD/ATI] Navi 23 [Radeon RX 6600/6600 XT/6600M] (rev c7)
```

## Instalación y configuración de Ollama

Para instalar Ollama en Ubuntu Server, utilizaremos el script de instalación proporcionado por el sitio oficial.

- Accedemos al sitio oficial **https://ollama.com/download**
- En la sección correspondiente a Linux, copia el comando de instalación o ejecuta el siguiente comando directamente desde la terminal del servidor:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

![](/img/ollamalocal/1.png)

- Este proceso tarda algunos minutos, dependiendo de la conexión de internet, si el proceso es correcto y detecto bien la tarjeta gráfica, se muestra un mensaje como el siguiente:

![](/img/ollamalocal/2.png)

- Una vez instalado Ollama, vamos a configurar el servicio para adaptarlo al hardware disponible en nuestro equipo. Para realizar esta configuración, utilizaremos systemd, el administrador de servicios de Ubuntu. Esto nos permitirá modificar los parámetros de ejecución de Ollama sin alterar directamente su archivo de servicio original. Ejecutamos el siguiente comando:


```bash
sudo systemctl edit ollama.service
```

Este comando abrirá un editor de texto donde podremos agregar configuraciones adicionales para el servicio ollama.service.

- En el editor, localizamos el comentario que indica el inicio del contenido del archivo de configuración: **### Anything between here and the comment below will become the contents of the drop-in file**.

Debajo de este comentario agregaremos los parámetros de configuración que utilizaremos para ajustar el servicio de Ollama.

Es importante tener en cuenta que los parámetros pueden modificarse según el hardware disponible y los requisitos de ejecución. Por ejemplo, podemos ajustar el uso de la memoria, el comportamiento del servicio y la forma en que Ollama administra los modelos.

En esta guía utilizaremos una configuración adaptada al hardware descrito anteriormente.

```bash
[Service]

# Exponemos la API en la red local
Environment="OLLAMA_HOST=0.0.0.0:11434"

# Obligatorio para que ROCm funcione en la RX 6600 (gfx1032 -> gfx1030)
Environment="HSA_OVERRIDE_GFX_VERSION=10.3.0"

# Mantiene el modelo cargado en memoria 30 minutos para evitar recargas lentas
Environment="OLLAMA_KEEP_ALIVE=30m"

# Comprime la caché KV en 8 bits para meter más contexto en 8 GB VRAM
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"

# Permite 2 modelos cargados a la vez (chat + autocompletado)
Environment="OLLAMA_MAX_LOADED_MODELS=2"

# Una petición a la vez por modelo: evita reservar memoria extra
Environment="OLLAMA_NUM_PARALLEL=1"
```

- Guardamos con ctrl + o y cerramos con ctrl + x.

- Reiniciamos el servicio.

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

## Configuración de Firewall

Para proteger el servidor y controlar el acceso a Ollama, vamos a configurar el firewall utilizando UFW, la herramienta de administración de reglas de firewall incluida en Ubuntu.

Primero, permitiremos las conexiones SSH para poder administrar el servidor de forma remota. Después, habilitaremos el acceso al puerto 11434, utilizado por Ollama, únicamente desde nuestra red local.

- Ejecutamos los siguientes comandos:

```bash
sudo ufw allow OpenSSH
sudo ufw allow from {tu-ip-local}/24 to any port 11434 proto tcp
sudo ufw enable
```

Nota: En la segunda regla, coloca el rango de direcciones de tu red local.

- Una vez activado el firewall, podemos verificar las reglas aplicadas con el siguiente comando:

```bash
sudo ufw status
```

## Descargar modelos de IA

En esta guía utilizaremos modelos de inteligencia artificial enfocados principalmente en tareas de programación, desarrollo de aplicaciones y asistencia técnica.

La selección de modelos se basa en el hardware disponible en nuestro servidor y en las necesidades del entorno de desarrollo. Buscaremos un equilibrio entre rendimiento, calidad de respuesta y consumo de memoria.

Los modelos seleccionados se pueden utilizar para diferentes tareas, como desarrollo de backend y frontend, generación y revisión de código, resolución de dudas técnicas y análisis de arquitectura.

Modelos seleccionados: 

- qwen2.5-coder:7b - Modelo principal de programación: chat, edición y refactors
- qwen3:8b - Razonamiento y arquitectura: comparar patrones de microservicios, depurar, dudas de cloud. Más lento por pensar antes de responder.
- qwen2.5-coder:3b - Autocompletado mientras escribes. Más preciso que el 1.5B, algo más lento.
- qwen3.5:9b - Razonamiento y tareas ligeras de agente. Con contexto largo puede pasar a CPU, y no cabe junto a otro modelo.
- qwen3.5:4b - Generar funciones y trabajar con contexto largo: deja VRAM libre para más contexto.

Aunque algunos modelos pueden ejecutarse utilizando la memoria de la GPU y la RAM del sistema, la cantidad de memoria disponible influye directamente en el rendimiento. Si un modelo no puede cargarse completamente en la VRAM, Ollama puede distribuir parte de su ejecución entre la GPU y la CPU, lo que puede reducir la velocidad de respuesta.

Por este motivo, comenzaremos utilizando modelos de 3B y 7B parámetros, para posteriormente probar modelos de mayor tamaño y evaluar su rendimiento en nuestro equipo.

- Para esta guía utilizaremos dos modelos de inteligencia artificial, cada uno destinado a una tarea específica dentro del entorno de desarrollo:
  - qwen2.5-coder:7b: será nuestro modelo principal para programación. Lo utilizaremos para generar código, desarrollar funciones, analizar errores y realizar consultas relacionadas con el desarrollo de aplicaciones backend y frontend.
  - qwen2.5-coder:1.5b: será nuestro modelo ligero para tareas de autocompletado y generación rápida de fragmentos de código. Debido a su menor tamaño, esperamos que ofrezca respuestas más rápidas y un consumo reducido de recursos.

```bash
ollama pull qwen2.5-coder:7b
ollama pull qwen2.5-coder:1.5b
```

Ollama descargará los modelos y los almacenará localmente, por lo que no será necesario volver a descargarlos cada vez que los utilicemos.

Una vez finalizadas las descargas, podremos verificar que los modelos se encuentran disponibles mediante el siguiente comando:

```bash
ollama list
```

- Una vez descargados los modelos, vamos a realizar una prueba para comprobar que Ollama puede ejecutar correctamente el modelo principal de programación. Ejecutamos el siguiente comando:

```bash
ollama run qwen2.5-coder:7b --verbose
```

Este comando inicia el modelo qwen2.5-coder:7b en la terminal y habilita el modo detallado (--verbose), que permite visualizar información adicional sobre el rendimiento durante la generación de respuestas.

- Una vez que termine de cargarse, podemos realizar una consulta directamente desde la terminal, por ejemplo:

```bash
>>> Explícame que es spring boot en 2 párrafos 
```

- Mientras se esta procesando la respuesta, podemos abrir otra terminal y ejecutar el siguiente comando para verificar que se esta usando la tarjeta gráfica.

```bash
ollama ps
```

![](/img/ollamalocal/3.png)

- Para este ejemplo nos muestra una velocidad de 43 tokens por segundo, lo cual esta muy bien y es el esperado para el hardware implementado con este modelo (la velocidad cambia de acuerdo al modelo).

![](/img/ollamalocal/4.png)

## Uso de modelos desde otra PC

- Para utilizar los modelos de Ollama desde Visual Studio Code, vamos a configurar la extensión Continue en el equipo cliente, desde el cual nos conectaremos al servidor de IA.

Continue permite integrar modelos de inteligencia artificial en VS Code para realizar tareas de programación, como generar código, explicar funciones, resolver errores y obtener sugerencias durante el desarrollo.

Para instalarla, desde VS Code vamos a la sección de Extensiones, la buscamos e instalamos:

![](/img/ollamalocal/5.png)

- Al terminar la instalación, se muestra un nuevo icono en la barra lateral de la extensión con el siguiente contenido:

![](/img/ollamalocal/6.png)

- En el equipo Linux donde tenemos instalado VS Code, abrimos una terminal y ejecutamos el siguiente comando:

```bash
nano ~/.continue/config.yaml
```

Este comando abre el archivo de configuración de Continue utilizando el editor de texto Nano.

En este archivo definiremos la conexión con nuestro servidor Ollama y especificaremos los modelos que utilizaremos para programación y autocompletado.

- Lo configuramos de la siguiente manera:

```bash
name: Servidor local ollama
version: 1.0.0
schema: v1
models:
  - name: Qwen2.5-Coder 7B
    provider: ollama
    model: qwen2.5-coder:7b
    apiBase: http://IP_SERVIDOR:11434
    roles:
      - chat
      - edit
      - apply
```

- Guardamos con ctrl + o y cerramos con ctrl + x 

- Regresamos a VS Code en el icono de Continue y podemos observar que ya se encuentra seleccionado el modelo que configuramos.

![](/img/ollamalocal/7.png)

- Para probar, escribir un mensaje, por ejemplo el mismo mensaje que probamos directo en el servidor, si las configuraciones son correctas, podemos obtener una respuesta.

![](/img/ollamalocal/8.png)

- De esta manera, ya podemos utilizar nuestro servidor Ollama desde otro equipo para realizar tareas de programación mediante VS Code. Sin embargo, también podemos aprovechar el segundo modelo que descargamos, qwen2.5-coder:1.5b, para realizar tareas de autocompletado de código. Volvemos a editar el archivo de configuración de la siguiente forma:

```bash
nano ~/.continue/config.yaml
```

```bash
name: Servidor local ollama
version: 1.0.0
schema: v1
models:
  - name: Qwen2.5-Coder 7B
    provider: ollama
    model: qwen2.5-coder:7b
    apiBase: http://IP_SERVIDOR:11434
    roles:
      - chat
      - edit
      - apply

  - name: Qwen2.5-Coder 1.5B (autocompletado)
    provider: ollama
    model: qwen2.5-coder:1.5b
    apiBase: http://IP_SERVIDOR:11434
    roles:
      - autocomplete
```

- Regresamos a VS Code y en la barra inferior podemos ver que Continue NE esta activo, lo cual indica que las configuraciones son correctas.

![](/img/ollamalocal/9.png)

- Al estar trabajando en un archivo podemos visualizar que el autocompletado esta funcionando correctamente:

![](/img/ollamalocal/10.png)

## Dejar activo los modelos hasta que se reinicie el servidor

De forma predeterminada, Ollama mantiene los modelos cargados en memoria durante un tiempo determinado después de su último uso. En nuestra configuración inicial, este tiempo es de 30 minutos.

Si deseamos evitar que los modelos se descarguen automáticamente y mantenerlos cargados mientras el servidor esté encendido, podemos utilizar el parámetro keep_alive de la API de Ollama.

El valor -1 indica que el modelo debe permanecer cargado indefinidamente.

Desde la terminal del servidor Ubuntu, ejecutamos los siguientes comandos:

```bash
curl -s http://localhost:11434/api/generate -d '{"model":"qwen2.5-coder:7b","keep_alive":-1}'
curl -s http://localhost:11434/api/generate -d '{"model":"qwen2.5-coder:1.5b","keep_alive":-1}'
ollama ps
```

Los comandos anteriores solicitan a Ollama que cargue ambos modelos y los mantenga disponibles hasta que se descarguen manualmente o se detenga el servicio.

Si deseamos detener un modelo, ejecutamos el siguiente comando:

```bash
ollama ps
ollama stop qwen2.5-coder:7b
```

## Conclusión

En esta guía aprendimos a instalar y configurar Ollama en un entorno local, utilizando Ubuntu Server 26.04 LTS y el hardware descrito anteriormente.

También configuramos el servidor para permitir conexiones desde otros equipos de nuestra red local y lo integramos con Visual Studio Code mediante la extensión Continue. De esta manera, podemos utilizar modelos de inteligencia artificial para tareas de programación, generación de código y autocompletado sin depender exclusivamente de servicios en la nube.

Una de las principales ventajas de este entorno es que podemos ejecutar modelos de IA de forma local para realizar tareas cotidianas y ligeras, mientras reservamos servicios en la nube como ChatGPT, Claude o Google Gemini para consultas más complejas, modelos de mayor capacidad o tareas que requieran recursos adicionales.

Finalmente, te recomiendo experimentar con diferentes modelos y configuraciones que puedan ejecutarse de manera fluida en tu hardware. Cada modelo ofrece distintas capacidades, velocidades de respuesta y requerimientos de memoria, por lo que es importante encontrar el que mejor se adapte a tus necesidades y flujo de trabajo.

Nota: La inteligencia artificial local no busca reemplazar necesariamente a los servicios en la nube, sino complementarlos, ofreciendo mayor privacidad, disponibilidad local y control sobre los recursos utilizados.

## Referencias

https://ollama.com/
