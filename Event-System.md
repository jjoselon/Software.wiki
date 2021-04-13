# Event System Component

> El componente **Event System** en si mismo esta diseñado como un administrador y facilitador de comunicación entre modulos del Event System.
1. Event System --> Hay dos Input modules que nos ofrece
( `Standalone Input Module`
  `Touch Input Module` )
Cada Module recibe y despacha eventos
2. Su proposito es mapear el input del hardware especifico
(Tal como touchpad, joystick, mouse, teclado, etc) en eventos que son
enviados via el **Messaging System**
3. Los ya construidos Input Modules estan diseñados para soportar
configuraciones de juegos comunes tales como touch input, controller
input keyboard input y mouse input. Ellos envian una variadad de eventos
para controlar en la aplicación. Para hacerlo debemos implementar
interfaces especificas en nuestros MonoBehaviours