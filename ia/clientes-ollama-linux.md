# Clientes para conectarse a un servidor de IA local con Ollama (GNU/Linux)

En una guía anterior configuramos Ubuntu Server 26.04 LTS como servidor de IA local utilizando Ollama. También explicamos cómo conectarnos desde VS Code mediante la extensión Continue.

En esta guía exploraremos otras alternativas para conectarnos al servidor desde equipos cliente con GNU/Linux, como Linux Mint, Ubuntu y Debian.

El objetivo es conocer diferentes herramientas, tanto de terminal como gráficas, que nos permitan aprovechar los modelos de IA alojados en nuestro servidor local. Nos centraremos principalmente en su uso como asistentes de chat y herramientas de apoyo para tareas de programación.

- [Servidor de IA en local con Ollama en Ubuntu Server 26 LTS](/ia/ia-local-ubuntu.md)

## Requisitos
- Servidor IA local con Ollama.
- Equipo cliente con GNU/Linux.
- El servicio SSH habilitado en el servidor para permitir conexiones remotas desde otro equipo Linux.
- Ambos equipos conectados a la misma red local, o con conectividad de red entre ellos.

## Cliente oficial Ollama (Terminal)

Una alternativa es utilizar el cliente oficial de Ollama desde nuestro equipo cliente, configurándolo para conectarse al servidor remoto.

De esta manera, podemos ejecutar comandos e interactuar con los modelos que se encuentran alojados en el servidor, sin necesidad de descargarlos ni ejecutarlos localmente en el equipo cliente.

Accedemos al sitio oficial **https://ollama.com/download**, en la sección correspondiente a Linux, copiar el comando de instalación o ejecutar el siguiente comando directamente desde la terminal del cliente:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Al terminar de descargar, vamos a detener el servicio de fondo para evitar que se consuma RAM y el uso del puerto 11434, usamos el siguiente comando:

```bash
sudo systemctl disable --now ollama
```

Para configurar el equipo cliente y establecer la conexión con el servidor de Ollama previamente configurado, debemos definir la dirección IP del servidor mediante la variable de entorno OLLAMA_HOST.
Ejecutamos los siguientes comandos desde la terminal del equipo cliente:

```bash
echo 'export OLLAMA_HOST=http://{IP_DEL_SERVIDOR}:11434' >> ~/.bashrc
source ~/.bashrc
```

Para comprobar que la conexión con el servidor se estableció correctamente, abrimos una terminal en el equipo cliente y ejecutamos el siguiente comando para listar los modelos disponibles en el servidor de Ollama:

```bash
ollama list
```

Si la conexión se realizó correctamente, se mostrará la lista de modelos descargados en el servidor. De esta manera, podemos verificar que el equipo cliente está accediendo a los modelos alojados de forma remota, sin necesidad de descargarlos nuevamente en el equipo local, por ejemplo:

```bash
qwen2.5-coder:7b
qwen2.5-coder:1.5b
```

Antes de comenzar a utilizar las herramientas cliente, vamos a crear un directorio donde almacenaremos nuestros proyectos y desde el cual ejecutaremos las aplicaciones.

Es recomendable trabajar dentro de un directorio específico para nuestros proyectos, en lugar de ejecutar herramientas de terminal directamente desde el directorio personal del usuario (/home/usuario).

Para ello, ejecutamos el siguiente comando:

```bash
mkdir -p ~/ollama/ejemplos
```

Ahora vamos a realizar una primera prueba para comprobar que podemos interactuar con los modelos alojados en nuestro servidor de Ollama.

Primero, nos ubicamos en el directorio de trabajo que creamos anteriormente y ejecutamos el modelo qwen2.5-coder:7b:

```bash
cd ~/ollama/ejemplos
ollama run qwen2.5-coder:7b --verbose
```

Una vez iniciado el modelo, podemos realizar preguntas directamente desde la terminal. Por ejemplo:

```bash
Explícame que es spring boot en 2 párrafos 
```

El parámetro --verbose permite mostrar información adicional sobre la ejecución, como estadísticas de generación y tiempos de procesamiento. Esto resulta útil para evaluar el rendimiento del modelo.

El modelo procesará la solicitud utilizando los recursos del servidor remoto y mostrará su respuesta en la terminal del equipo cliente, si la conexión y configuración son correctas, podemos observar una respuesta similar a la siguiente:

```bash
>>> Explícame que es spring boot en 2 párrafos 
Spring Boot es un framework de desarrollo de aplicaciones web y de backend para Java que promueve la simplicidad 
y la productividad en la construcción de aplicaciones modernas. Fue creado por Pivotal Software en 2013 y se ha 
convertido en uno de los frameworks de Java más populares.

Spring Boot simplifica la configuración y la configuración de aplicaciones de Spring, permitiendo a los 
desarrolladores crear aplicaciones funcionales y escalables con menos código y configuración. Ofrece un modelo 
de configuración basado en properties y YAML, que facilita la gestión de diferentes entornos de desarrollo y 
producción. Además, Spring Boot incluye automáticamente un servidor web de desarrollo incorporado (como Tomcat, 
Jetty o Undertow), lo que facilita el lanzamiento y la prueba de aplicaciones sin la necesidad de configurar 
servidores externos.

total duration:       4.439347724s
load duration:        2.731971ms
prompt eval count:    44 token(s)
prompt eval duration: 120.531ms
prompt eval rate:     365.05 tokens/s
eval count:           185 token(s)
eval duration:        4.310072s
eval rate:            42.92 tokens/s
>>> Send a message (/? for help)
```

Para salir, escribimos el siguiente comando:

```bash
>>> /bye
```

## OpenCode como cliente de Ollama (Terminal)

OpenCode es un agente de programación de código abierto que permite utilizar diferentes modelos de inteligencia artificial para asistirnos en tareas de desarrollo de software. En este caso, lo configuraremos para conectarse a nuestro servidor local de Ollama y aprovechar los modelos disponibles de forma remota.

Accedemos al sitio oficial **https://opencode.ai/es**, en la sección correspondiente a Terminal > Linux, copiar el comando de instalación o ejecutar el siguiente comando directamente desde la terminal del cliente:

```bash
curl -fsSL https://opencode.ai/v2/install | bash
```

Una vez finalizada la instalación, podemos iniciar OpenCode desde la terminal. Para ello, nos ubicamos en el directorio de trabajo creado anteriormente y ejecutamos:

```bash
cd ~/ollama/ejemplos
opencode
```

Al iniciar, OpenCode utilizará este directorio como espacio de trabajo para nuestros proyectos.

Para conectar OpenCode con nuestro servidor de Ollama, debemos configurar el proveedor correspondiente en su archivo de configuración.

Abrimos el archivo opencode.json con el siguiente comando:

```bash
nano ~/.config/opencode/opencode.json
```

Ingresar la siguiente configuración, colocar en **model** el modelo descargado, en este caso ollama/qwen2.5-coder:7b y colocar la IP del servidor:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen2.5-coder:7b",
  "providers": {
    "ollama": {
      "settings": {
        "baseURL": "http://IP_SERVIDOR:11434/v1"
      }
    }
  }
}
```

Guardamos con ctrl + o y cerramos con ctrl + x.

Una vez guardados los cambios en el archivo de configuración, regresamos a la terminal donde tenemos OpenCode en ejecución y lo reiniciamos para que cargue la nueva configuración, para ello, ejecutamos los siguientes comandos:

```bash
/exit
opencode
```

El primer comando cierra la sesión actual de OpenCode y el segundo vuelve a iniciar la aplicación, permitiendo que se apliquen los cambios realizados en la configuración del proveedor Ollama.

Si la configuración se realizo de forma correcta, al ejecutarse opencode podemos visualizar el modelo configurado:

![](/img/ollamacliente/1.png)

Para comprobar que OpenCode está detectando correctamente los modelos disponibles en nuestro servidor de Ollama, utilizamos el comando **/models** dentro de la aplicación.

Se mostrará una lista con los modelos que se encuentran descargados en el servidor. En este ejemplo, contamos con varios modelos adicionales, por lo que la lista será similar a la siguiente:

![](/img/ollamacliente/2.png)

Para continuar con las pruebas, vamos a mantener seleccionado nuestro modelo predeterminado: qwen2.5-coder:7b.

Vamos a realizar una consulta para comprobar el funcionamiento de OpenCode utilizando el modelo seleccionado:

```bash
Explícame que es spring boot en 2 párrafos
```

Sin embargo, en este punto nos encontraremos con un inconveniente: OpenCode no mostrará la respuesta que esperamos. Esto se debe a que el modelo seleccionado, qwen2.5-coder:7b, no cuenta con la compatibilidad necesaria para trabajar correctamente con las funciones de agente que utiliza OpenCode.

El resultado se muestra de la siguiente manera:

![](/img/ollamacliente/3.png)

Para solucionar este inconveniente, necesitamos utilizar un modelo que sea compatible con las capacidades de agente de OpenCode.

En este ejemplo utilizaremos qwen3.5:9b. Primero debemos descargarlo en nuestro servidor de Ollama, ejecutando el siguiente comando desde el equipo servidor:

```bash
ollama pull qwen3.5:9b
```

Una vez finalizada la descarga, el modelo estará disponible para utilizarlo desde OpenCode en nuestro equipo cliente.

![](/img/ollamacliente/4.png)

Después de descargar qwen3.5:9b, volvemos a OpenCode, seleccionamos el nuevo modelo y ejecutamos nuevamente la consulta anterior.

En esta ocasión esperamos obtener una respuesta correcta; sin embargo, nos encontraremos con otro error.

![](/img/ollamacliente/5.png)

Esto se debe a que herramientas como OpenCode, al funcionar como agentes de programación, envían instrucciones y contexto adicionales al modelo. Esto requiere una ventana de contexto mayor que la utilizada normalmente en una interacción de chat.

Para solucionar este problema, vamos a incrementar la longitud del contexto que utiliza Ollama.
Desde el equipo servidor, ejecutamos el siguiente comando para editar la configuración del servicio:

```bash
sudo systemctl edit ollama.service
```

En el editor que se abrirá, agregamos la siguiente línea:

```bash
Environment="OLLAMA_CONTEXT_LENGTH=65536"
```

Esta configuración establece una ventana de contexto de 65 536 tokens, permitiendo que Ollama procese solicitudes más extensas, como las que generan los agentes de programación.

El archivo de configuración debe quedar de la siguiente manera:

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

# Ajustar el contexto
Environment="OLLAMA_CONTEXT_LENGTH=65536"
```

*Nota: El valor de OLLAMA_CONTEXT_LENGTH establece el contexto predeterminado de Ollama. El modelo también debe admitir ese tamaño de contexto y contar con memoria suficiente para procesarlo.*

Guardamos con ctrl + o y cerramos con ctrl + x.

Reiniciamos el servicio.

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Volvemos a ejecutar opencode, seleccionar el modelo de **qwen3.5:9b** y realizar la prueba anterior:

![](/img/ollamacliente/6.png)

En esta ocasión obtenemos una respuesta como la que esperábamos. Sin embargo, podemos observar que la velocidad de generación disminuyó considerablemente, alcanzando aproximadamente 18 tokens por segundo (tok/s).

Esto se debe principalmente a que qwen3.5:9b es un modelo más grande y, debido a las limitaciones de hardware de nuestro servidor, se ejecuta en modo híbrido, utilizando tanto la VRAM de la tarjeta gráfica como la RAM del sistema. Esta distribución de carga incrementa los tiempos de procesamiento y reduce la velocidad de generación.

Como alternativa, podemos utilizar un modelo más ligero que también sea compatible con las funciones de agente de OpenCode. En este ejemplo utilizaremos qwen3.5:4b.

Primero, debemos descargarlo en el servidor de Ollama:

```bash
ollama pull qwen3.5:4b
```

Una vez finalizada la descarga, regresamos a OpenCode, seleccionamos el modelo qwen3.5:4b y ejecutamos nuevamente la consulta de prueba.

![](/img/ollamacliente/7.png)

En esta prueba podemos observar que la velocidad de generación aumentó considerablemente, alcanzando aproximadamente 48 tokens por segundo (tok/s). Esto nos indica que el modelo qwen3.5:4b se ejecuta de manera más eficiente en nuestro servidor, aprovechando la VRAM disponible de la tarjeta gráfica.

En comparación con el modelo anterior (qwen3.5:9b), obtenemos una respuesta mucho más rápida y fluida.

Sin embargo, debemos tener en cuenta que, al tratarse de un modelo más pequeño, sus capacidades de razonamiento, comprensión y programación pueden ser inferiores a las de un modelo con mayor número de parámetros.

Por lo tanto, la elección del modelo dependerá del equilibrio que busquemos entre velocidad de respuesta y calidad de los resultados.

### Otras alternativas para terminal

En esta guía revisamos dos herramientas que podemos utilizar desde la terminal para conectarnos a nuestro servidor de IA local: **Ollama CLI** y **OpenCode**.

Sin embargo, existen otras alternativas que también podemos configurar para trabajar con modelos de IA locales. Algunas de ellas son:

- Claude Code
- Codex CLI
- Aider
- Qwen Code

Estas herramientas ofrecen funcionalidades similares, pero cada una cuenta con características, ventajas y formas de configuración propias. Algunas están más orientadas a la programación asistida, mientras que otras ofrecen flujos de trabajo basados en agentes.

Te recomiendo probar las diferentes alternativas y evaluar cuál se adapta mejor a tus necesidades y flujo de trabajo diario.

## Open WebUI (Web)

Si nuestro objetivo es utilizar los modelos de IA como un asistente de chat, sin necesidad de recurrir a herramientas de terminal, contamos con Open WebUI.

Open WebUI es una plataforma de código abierto que proporciona una interfaz gráfica accesible desde el navegador web. Permite conectarnos a diferentes modelos de inteligencia artificial, tanto locales como alojados en servicios en la nube.

En nuestro caso, la utilizaremos como cliente para conectarnos al servidor de Ollama y aprovechar los modelos que tenemos instalados, pero desde una interfaz gráfica, similar a la de otros asistentes de IA.

Para instalar Open WebUI contamos con dos alternativas:

- Instalación en el servidor mediante Docker: consiste en instalar y configurar Open WebUI directamente en nuestro servidor Ubuntu Server 26.04. Esta opción es recomendable si queremos que la aplicación se ejecute de forma permanente en el servidor y esté disponible para acceder desde cualquier dispositivo conectado a nuestra red local.

- Instalación en el equipo cliente mediante UV: permite ejecutar Open WebUI de manera independiente en nuestro equipo cliente, utilizando la herramienta UV para instalar y administrar sus dependencias. Posteriormente, configuramos la conexión para que utilice la dirección IP de nuestro servidor Ollama.

Para esta guía vamos a utilizar la primera alternativa, instalando Open WebUI directamente en el servidor mediante Docker. De esta manera, centralizamos los servicios y podemos acceder a la interfaz web desde diferentes dispositivos de nuestra red local.

### Instalación de Docker en Ubuntu Server 26.04

Desde nuestro servidor con Ubuntu Server 26.04 vamos a instalar Docker utilizando los paquetes disponibles directamente en los repositorios oficiales de Ubuntu. Para ello, ejecutamos los siguientes comandos:

```bash
sudo apt update
sudo apt install docker.io docker-compose-v2 -y
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

Cerramos sesión y volvemos a entrar para que se aplique el grupo, probamos con **docker ps** (usuario normal) que se pueda ejecutar y no nos muestre error.

Una vez finalizada la instalación de Docker, tenemos dos alternativas para ejecutar Open WebUI: utilizar directamente el comando docker run o definir los servicios mediante un archivo docker-compose.yml y administrarlos con Docker Compose.

Para mantener este ejemplo sencillo y facilitar la puesta en marcha, vamos a utilizar la primera alternativa, ejecutando el contenedor directamente mediante docker run.

### Contenedor de open-webui

Desde nuestro servidor Ubuntu Server 26.04, ejecutamos el siguiente comando:

```bash
docker run -d \
  --name open-webui \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -e WEBUI_SECRET_KEY="$(openssl rand -hex 32)" \
  -e ENABLE_SIGNUP=true \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
```

Si tenemos habilitado UFW en nuestro servidor, debemos permitir que los contenedores de Docker puedan comunicarse con el servicio de Ollama.

Para ello, ejecutamos el siguiente comando:

```bash
sudo ufw allow from 172.17.0.0/16 to any port 11434
```

Esta regla permite las conexiones hacia el puerto 11434 de Ollama desde las direcciones IP pertenecientes al rango 172.17.0.0/16, que corresponde a la red bridge predeterminada de Docker.

De esta manera, Open WebUI podrá comunicarse con Ollama desde el contenedor, sin necesidad de exponer el puerto de Ollama a toda la red local.

### Uso de open-webui

Al terminar de iniciar el contenedor, accedemos desde el equipo cliente en la siguiente URL: **http://{IP-Servidor}:3000**

![](/img/ollamacliente/8.png)

Clic en **Empezar** para crear la cuenta de administrador.

![](/img/ollamacliente/9.png)

Una vez que se crea la cuenta de administrador, podemos visualizar el panel de Open WebUI.

![](/img/ollamacliente/10.png)

![](/img/ollamacliente/11.png)

Al ingresar, encontraremos una interfaz gráfica similar a la de otros asistentes de inteligencia artificial, como ChatGPT o Gemini.

En la pantalla principal podremos observar los modelos que tenemos descargados actualmente en nuestro servidor de Ollama. Desde aquí podemos seleccionarlos e interactuar con ellos mediante una interfaz de chat, sin necesidad de utilizar la terminal.

![](/img/ollamacliente/12.png)

Probamos el chat solicitandole algo, por ejemplo, la prueba que siempre realizamos en esta guía:

![](/img/ollamacliente/13.png)

Si deseamos utilizar otro modelo, simplemente lo seleccionamos desde la interfaz de Open WebUI. De esta manera, podemos cambiar entre los diferentes modelos que tenemos descargados en nuestro servidor de Ollama.

Debemos recordar que, debido a las limitaciones de hardware de nuestro servidor, lo recomendable es mantener un solo modelo principal en ejecución o, como alternativa, utilizar un modelo pequeño adicional para tareas de autocompletado de código, tal como vimos en la guía anterior.

Esto nos permitirá aprovechar mejor los recursos disponibles y evitar un consumo excesivo de memoria RAM y VRAM que pueda afectar el rendimiento del servidor.

![](/img/ollamacliente/14.png)

## Visual Studio Code - Continue (Editor de código)

En la guía anterior, donde configuramos nuestro servidor de IA local con Ollama, también realizamos la integración con Continue mediante VS Code.

En esta sección vamos a repasar dicha configuración y realizar nuevamente el proceso para conectar VS Code con nuestro servidor de Ollama.

Para comenzar, abrimos VS Code, nos dirigimos a la sección Extensiones y buscamos **Continue** en el marketplace.

![](/img/ollamacliente/15.png)

Una vez instalada la extensión Continue, vamos a configurar la conexión con nuestro servidor de Ollama.

Abrimos una terminal en el equipo cliente y ejecutamos el siguiente comando para editar el archivo de configuración:

```bash
nano ~/.continue/config.yaml
```

Agregamos la siguiente configuración:

```bash
name: Servidor local Ollama
version: 1.0.0
schema: v1
models:
  - name: qwen2.5-coder:7b (Chat y edición)
    provider: ollama
    model: qwen2.5-coder:7b
    apiBase: http://IP_SERVIDOR:11434
    roles: [chat, edit, apply]
  - name: Qwen2.5-Coder 1.5B (autocompletado)
    provider: ollama
    model: qwen2.5-coder:1.5b
    apiBase: http://IP_SERVIDOR:11434
    roles: [autocomplete]
```

*Nota: Reemplaza IP_SERVIDOR por la dirección IP local del equipo donde se encuentra instalado Ollama.*

Con esta configuración tendremos dos modelos disponibles dentro de Continue:
- qwen2.5-coder:7b: modelo principal para interactuar mediante el chat y realizar tareas de edición de código.
- qwen2.5-coder:1.5b: modelo más pequeño destinado a las sugerencias y el autocompletado de código.

Utilizar un modelo pequeño para autocompletado y otro de mayor tamaño para chat y edición puede ser una buena estrategia para distribuir las tareas. Sin embargo, debemos considerar que ambos modelos compiten por los recursos de memoria RAM y VRAM del servidor.

Si observamos que Ollama descarga un modelo de la memoria para cargar el otro, podemos optar por utilizar un solo modelo para evitar estos cambios constantes y mantener un rendimiento más estable.

Una vez guardados los cambios en el archivo de configuración, regresamos a VS Code y abrimos la extensión Continue.

En la interfaz podremos observar que nuestro servidor de Ollama se encuentra configurado correctamente y que tenemos seleccionado el modelo **qwen2.5-coder:7b**, que utilizaremos como modelo principal para las tareas de chat y edición de código.

Desde este punto ya podemos comenzar a interactuar con nuestro modelo directamente desde VS Code, utilizando los recursos de nuestro servidor de IA local.

![](/img/ollamacliente/16.png)

De igual manera, podemos comprobar que el modelo configurado para autocompletado está funcionando correctamente.

Al escribir código en el editor de VS Code, Continue mostrará sugerencias automáticamente, permitiéndonos aceptar las propuestas y completar fragmentos de código sin tener que escribirlos manualmente.

Con esto confirmamos que ambos modelos están correctamente integrados: uno para las tareas de chat y edición de código, y otro para el autocompletado.

![](/img/ollamacliente/17.png)

## Zed (Editor de código)

Zed es un editor de código moderno que destaca por su velocidad y bajo consumo de recursos en comparación con alternativas como VS Code.

Aunque no cuenta con todas las funcionalidades y extensiones que ofrece VS Code, proporciona un entorno de desarrollo ágil y eficiente que puede resultar muy útil para determinados flujos de trabajo.

Por ello, es una buena alternativa a considerar si buscamos un editor ligero y rápido para trabajar con nuestros proyectos y aprovechar los modelos de IA de nuestro servidor local.

Para instalarlo, desde el equipo cliente, ejecutamos el siguiente comando:

```bash
curl -f https://zed.dev/install.sh | sh
```

Al terminar la instalación, abrimos el editor y vamos a configurar el proveedor, abrimos los ajustes con Ctrl+,

![](/img/ollamacliente/18.png)

Clic en **Edit in settings.json** y colocar la siguiente configuración:

```json
{
  "language_models": {
    "ollama": {
      "api_url": "http://IP_SERVIDOR:11434",
      "context_window": 16384
    }
  }
}
```

Dependiendo de las demás configuraciones y preferencias establecidas en el editor, la configuración general de Zed puede variar. Sin embargo, una configuración básica para trabajar con nuestro servidor de Ollama debería verse de forma similar a la siguiente:

![](/img/ollamacliente/19.png)

Recuerda reemplazar IP_SERVIDOR por la IP real.

Para comenzar a trabajar con Zed, abrimos un proyecto seleccionando alguna de las carpetas que creamos anteriormente.

Si la configuración se realizó correctamente, podremos observar en el panel lateral izquierdo la sección de inteligencia artificial. Desde aqui podemos seleccionar cualquiera de los modelos que tenemos descargados en nuestro servidor de Ollama e interactuar con ellos directamente desde el editor.

De esta manera, podemos utilizar Zed como entorno de desarrollo y aprovechar la capacidad de procesamiento de nuestro servidor de IA local.

![](/img/ollamacliente/20.png)

![](/img/ollamacliente/21.png)

## Conclusión

En esta guía revisamos diferentes alternativas para conectarnos a nuestro servidor de IA local mediante Ollama desde un equipo cliente con GNU/Linux.

Exploramos herramientas de terminal, como Ollama CLI y OpenCode; plataformas web, como Open WebUI; y editores de código, como VS Code con Continue y Zed.

Como pudimos observar, existen diferentes formas de aprovechar los modelos de IA alojados en nuestro servidor, dependiendo del tipo de tareas que necesitemos realizar.

Te recomiendo probar las distintas herramientas y modelos disponibles, evaluar su rendimiento y elegir aquellos que mejor se adapten a tus necesidades y flujo de trabajo diario.

## Referencias

https://ollama.com/

https://opencode.ai/

https://zed.dev/
