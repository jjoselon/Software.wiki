# Animaciones

1. Asignar el componente Animator al Prefab
2. Crear un **Animator Controller** dentro de un folder **Animations** y asignarselo a la propiedad `controller` del componente Animator previamente asignado al Prefab
3. Ahora necesitaremos crear las animaciones que nuestro **Animator Controller** usara (Estas animaciones son assets de nuestro proyecto)
4. La ventana de animación se abre desde **Window > Animation > Animation**
5. Se debe tener seleccionado el Prefab para que aparezca el mensaje "To begin animating [Prefab/GameObject name], create an Animation Clip"
6. Creamos un clip (un archivo .anim) dentro de un directorio **AnimationsClips**
7. Para crear una ilusión de movimiento podemos cambiar el sprite usado por el componente **Sprite Renderer** por cada frame
8. Notar que el timeline tiene 60 líneas verticales entre 0:00 y 1:00, lo que significa que la animación correrá 60 frames por segundo, lo que significa que Unity renderizara el **sprite 60 veces** por segundo
9. Después de crear todos nuestros clips es momento de configurar nuestro Controller **Animator Controller** que creamos anteriormente


### Construyendo el controller
> Un controller define como las animaciones se relacionan y como es que pasan de una a otra

1. Para abrir la ventana de animator y editar el controller **Windows > Animation > Animator**
2. El animator tiene dos partes: A la izquierda el **Layer** y **Parameters**. Y a la derecha el **Animator State Machine**
> Los **Parameters** son usados por nuestros scripts para darle información a el **Controller**
> El **Animator State Machine** es un grafo de todos los "estados" (clips) de nuestra animación y como ocurre su transicción del uno al otro.

El **Animator State Machine** tiene un estado inicial llamado "Entry" el cual significa que la animación empezara a correr cuando el juegue inicie
