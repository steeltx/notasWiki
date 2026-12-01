# Ejecutar Spring Initializr en Docker

En esta guía se describen los pasos para ejecutar localmente **Spring Initializr**  mediante Docker en una distribución GNU/Linux.

Actualmente, Spring Initializr permite generar proyectos usando Spring Boot 4.x, sin embargo, en determinadas situaciones, como al seguir un curso, mantener un sistema legacy o trabajar con proyectos que requieren una versión específica, puede ser necesario usar Spring Boot 3.x.

En estos casos, es posible ejecutar la herramienta de forma local y configurar la versión de Spring Boot que deseamos usar, esto permite generar proyectos compatibles con los requisitos de nuestros desarrollos.

## Requerimientos
- Sistema operativo Linux Mint / Debian
- Docker

## Instalación Docker

https://docs.docker.com/engine/install/ubuntu/

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

- Actualizar los repositorios.

```bash
sudo apt update
```

- Instalar la última versión.

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Configuración de Spring Initializr

- Crear la carpeta en el sistema para guardar los archivos, en este ejemplo se realiza en /opt/docker, pero se puede realizar en el directorio que desee.

```bash
mkdir -p /opt/docker/spring-initializr
cd /opt/docker/spring-initializr
```

- Descargamos el código fuente de Spring Initializr desde su repositorio oficial de GitHub. Para ello, ejecutamos el siguiente comando en la terminal.

```bash
git clone https://github.com/spring-io/start.spring.io.git
```

- Este comando crea un directorio llamado start.spring.io en la ubicación actual, donde se almacenará el código fuente del proyecto, ingresamos a dicho directorio con el comando.

```bash
cd start.spring.io
```

- Después de clonar el repositorio, este se encontrará en su rama predeterminada, que contiene los cambios más recientes y puede estar configurada para generar proyectos con Spring Boot 4.x. En nuestro caso, necesitamos utilizar una versión de Spring Initializr que todavía permita generar proyectos con Spring Boot 3.5.x. Para localizar el commit en el que se eliminó el soporte para esta línea de versiones, ejecutamos el siguiente comando:

```bash
git log --oneline --grep="Remove support for Boot 3.5.x"
```

- Este comando busca en el historial de Git los commits cuyo mensaje contiene el texto indicado. Una vez localizado el commit que elimina el soporte para Spring Boot 3.5.x, podremos utilizarlo como referencia para regresar al estado anterior del repositorio, en el que todavía se permitía generar proyectos con dicha versión.

- El comando anterior muestra el identificador (ID) del commit en el que se eliminó el soporte para Spring Boot 3.5.x. Como necesitamos utilizar una versión de Spring Initializr que todavía permita generar proyectos con Spring Boot 3.5.x, debemos posicionarnos en el commit inmediatamente anterior al cambio.

Para ello, ejecutamos el siguiente comando, sustituyendo el identificador por el commit obtenido en el paso anterior:

```bash
git checkout a076607f~1
```
- En este caso, a076607f corresponde al ID del commit encontrado, mientras que ~1 indica que queremos movernos a su commit padre, es decir, al estado anterior del repositorio. De esta manera, podremos utilizar una versión de Spring Initializr que conserve el soporte para Spring Boot 3.5.x.

- El siguiente paso es crear el directorio donde se almacenarán todas las dependencias necesarias, para ello, vamos a la carpeta principal y creamos el directorio indicado.

```bash
cd /opt/docker/spring-initializr/start.spring.io
mkdir .m2
```

- Este directorio se utilizará posteriormente como volumen de Docker para almacenar las dependencias de Maven.

- Realizamos la compilación del proyecto con el siguiente comando:

```bash
docker run --rm -it \
  -v "$PWD:/workspace" \
  -v "$PWD/.m2:/root/.m2" \
  -w /workspace \
  maven:3.9-eclipse-temurin-17 \
  mvn clean install -DskipTests
```

- Parámetros utilizados:
    - --rm: elimina el contenedor una vez que finaliza la ejecución.
    - -it: permite ejecutar el proceso de forma interactiva en la terminal.
    - -v "$PWD:/workspace": monta el directorio actual del sistema anfitrión en /workspace dentro del contenedor. Esto permite que Maven acceda al código fuente y que los archivos generados permanezcan disponibles en Linux. 
    - -v "$PWD/.m2:/root/.m2": monta el directorio .m2 creado anteriormente en la ubicación donde Maven almacena sus dependencias dentro del contenedor.
    - -w /workspace: establece /workspace como directorio de trabajo.
    - maven:3.9-eclipse-temurin-17: utiliza una imagen de Docker que contiene Maven 3.9 y Java 17.
    - mvn clean install: limpia los archivos generados anteriormente, compila el proyecto, ejecuta las fases correspondientes del ciclo de construcción y empaqueta.
    - -DskipTests: omite la ejecución de las pruebas durante la compilación.

- Al terminar, ajustamos los permisos para el usuario actual

```bash
cd /opt/docker/spring-initializr/start.spring.io
sudo chown -R "$USER:$USER" .
```

- Al ejecutar el comando por primera vez se va a descargar la imagen del JDK 17 indicada, una vez descargada la imagen, maven inicia el proceso de descarga de dependencias, este proceso tarda un par de minutos dependiendo la conexión de internet.

![](/img/springinitializr/1.png)

- Una vez finalizada la compilación, podemos iniciar el servidor web de Spring Initializr utilizando el perfil local, en caso de ser necesario, podemos cambiar el puerto 8090 por el deseado.

```bash
cd /opt/docker/spring-initializr/start.spring.io

docker run --rm -it \
  -p 8090:8080 \
  -v "$PWD:/workspace" \
  -v "$PWD/.m2:/root/.m2" \
  -w /workspace/start-site \
  maven:3.9-eclipse-temurin-17 \
  mvn spring-boot:run \
  -Dspring-boot.run.profiles=local
```

Una vez que la aplicación haya iniciado correctamente, abrimos un navegador web y accedemos a la siguiente dirección:

http://localhost:8090

Spring Initializr estará disponible para generar proyectos utilizando la versión de Spring Boot compatible con el commit seleccionado anteriormente.

![](/img/springinitializr/2.png)

Para detener la aplicación, regresamos a la terminal donde se está ejecutando el contenedor y presiona Ctrl + C.

## Referencias

https://docs.docker.com/engine/install/ubuntu/

https://github.com/spring-io/start.spring.io
