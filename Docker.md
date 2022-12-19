![Docker](https://d1.awsstatic.com/acs/characters/Logos/Docker-Logo_Horizontel_279x131.b8a5c41e56b77706656d61080f6a0217a3ba356d.png)

### Construir una imagen a partir de `Dockerfile`
`docker build --tag [custom_image_name[:tag_name]] .`
> `custom_image_name` hace referencia al nombre que queremos darle a la imagen que queremos construir (no olvidar el punto final)
* Ejemplo sin tag: `docker build --tag python-docker .`
* Ejemplo con tag: `docker build --tag python-docker:version1 .`
 
### Ejecutar/Correr una imagen dentro de un contenedor
`docker run [image_name[:tag_name]]`

* Ejemplo sin tag: `docker run python-docker`
* Ejemplo con tag: `docker run python-docker:version1`

### Ejecutar/Correr una imagen dentro de un contenedor en un puerto
`docker run --publish [host port]:[container port] [image_name[:tag_name]]`

* Ejemplo: `docker run --publish 8000:5000 python-docker`

### Ejecutar/Correr una imagen dentro de un contenedor en "detached mode"
> "detached mode" se le conoce también como "In the background"

`docker run --detach [image_name[:tag_name]]`

### Ejecutar/Correr una imagen dentro de un contenedor dandole un nombre al contenedor
`docker run --name [container_name_here] [image_name[:tag_name]]`

* Ejemplo: `docker run --name rest-server python-docker`

### Eliminar un contenedor
`docker rm [Container Id]`

### Ejecutar un comando dentro de un contenedor
`docker exec -it [container_name_or_id_here] /bin/bash`

### Ejecutar un comando dentro de un contenedor como usuario root
`docker exec -it --user=root [container_name_or_id_here] /bin/bash`

### Listar imagenes
`> docker image ls`
**Output**
```
REPOSITORY                TAG       IMAGE ID       CREATED         SIZE
hello-world               latest    feb5d9fea6a5   9 months ago    13.3kB
sotobotero/udemy-devops   0.0.1     37af101e3eb7   16 months ago   189MB
```
* REPOSITORY: Indica el nombre de la imagen
* TAG: Versión de la imagen
* IMAGE ID: Identificador de la imagen
* CREATED: Cuando fue creada la imagen
* SIZE: Su tamaño en memoria

***
### Listar los contenedores 
> _Que son los procesos ya en ejecución, es decir lo que hemos creado a partir de estas imagenes_
`> docker ps --all` ( La opción --all nos devuelve incluso los contenedor detenidos, si queremos todos sin importar su estado entonces no usamos esta opción)
**Output**
```
CONTAINER ID   IMAGE                           COMMAND             CREATED          STATUS                        PORTS     NAMES
4078497bce31   sotobotero/udemy-devops:0.0.1   "sh /appshell.sh"   29 minutes ago   Exited (130) 18 minutes ago             facturacionapp
0fe13c2211e5   hello-world                     "/hello"            5 hours ago      Exited (0) 5 hours ago                  priceless_brown
```
* CONTAINER ID: Identificador único del contenedor
* IMAGE: Nombre de la imagen a partir de la cual se "creo/ejecuto" el contenedor. La imagen corriendo dentro del contenedor.
* COMMAND: Comando que fue usado para iniciar el contenedor
* CREATED: Fecha de creación del contenedor
* STATUS: Estado del contenedor
* PORTS: Puertos expuestos
* NAMES: Nombre(s) dado(s) al contenedor.