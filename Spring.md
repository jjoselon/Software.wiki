# Implementing services
1. Creamos una interfaz con los métodos que necesitemos e.g: IVacantesService
```java
package com.elempleo.trabajosihay.service;

import java.util.List;

public interface IVacantesService {
    public List<String> buscarTodas();
}
```
2. Creamos una clase dentro del mismo paquete que implemente esa interfaz con el prefijo 'Impl' e.g VacantesServiceImpl :
```java
package com.elempleo.trabajosihay.service;

import java.util.LinkedList;
import java.util.List;

public class VacantesServiceImpl implements IVacantesService {

	private List<String> lista = null;
	
	public VacantesServiceImpl() {
		// init logic
		lista = new LinkedList<String>();
		lista.add("element1");
	}
	
	@Override
	public List<String> buscarTodas() {
		
		return lista;
	}

}
```
3. Inyectar una instancia de una clase de servicio en un controlador:
* Debemos configurar nuestra clase de servicio como un componente para que sea incluido como un Bean dentro del contenedor de beans de spring. Para hacer esto debemos anotar nuestra clase de servicio **VacantesServiceImpl** con la anotación `@Service`. Es recomendable que la anotación valla en la clase que implementa la interfaz y no en la interfaz.
```java
package com.elempleo.trabajosihay.service;

import java.util.LinkedList;
import java.util.List;

import org.springframework.stereotype.Service;

@Service
public class VacantesServiceImpl implements IVacantesService {

	private List<String> lista = null;
	
	public VacantesServiceImpl() {
		// init logic
		lista = new LinkedList<String>();
		lista.add("element1");
	}
	
	@Override
	public List<String> buscarTodas() {
		
		return lista;
	}

}

```
* Después de arrancar nuestra aplicación Spring escaneara todos los paquetes de nuestra aplicación. Spring al encontrar una clase marcada con la anotación `@Service` Spring automaticamente creara una nueva instancia de esta clase y la dejara dentro del contenedor de beans lista para poder ser usada. Por defecto las clases de servicio tienen un alcanze Singleton. Una sola instancia de clase por toda la aplicación.
* Una vez que Spring instancia la clase de servicio ya la podemos inyectar/usar en cualquier parte de nuestra aplicación. En nuestro caso como estamos creando una aplicación web necesitamos inyectar esto en los controladores. De esta forma tendremos toda la lógica de negocio de nuestra aplicación en las clases de servicio y en los controlador solo dejaremos la lógica de procesamiento de las peticiones HTTP.
* Para inyectar la instancia de nuestra clase de servicio en nuestro controlador lo mas común es usar la anotación `@Autowired` de Spring:

```java
package com.elempleo.trabajosihay.controller;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import com.elempleo.trabajosihay.service.IVacantesService;

@RequestMapping("/home")
@Controller
public class HomeController {

	@Autowired
	private IVacantesService serviceVacantes; // Debe ser del tipo de la interfaz, ya que mas adelante podremos tener mas clases con lógica diferente que implementen esta misma interfaz.
       // Spring va a buscar automaticamente dentro de su contenedor de beans una instancia del tipo de la interfaz 'IVacantesService'. Al encontrarla la inyecta y podremos usar cualquiera de sus métodos.
	
	@GetMapping("/index")
	public String index(Model model) {
		List<String> lista = serviceVacantes.buscarTodas();
		
		model.addAttribute("extension", "jpg");
		return "home/index";
	}
}
```

# Ways to Send POST request
1. Without Data Binding
```
[GET] /trabajosihay/src/main/java/com/elempleo/trabajosihay/controller/AccountController.java::formCreateNewAccount
[POST] /trabajosihay/src/main/java/com/elempleo/trabajosihay/controller/AccountController.java::saveAccount
```  
2. With Data Binding <3
```
[GET] /trabajosihay/src/main/java/com/elempleo/trabajosihay/controller/VacanteController.java::formCreateNewVacante
[POST] /trabajosihay/src/main/java/com/elempleo/trabajosihay/controller/VacanteController.java::saveVacante
```

# @Bean annotation [See](https://www.udemy.com/course/spring-framework-desarrollo-web-spring-mvc/learn/lecture/17514336#content)
> Esta anotación básicamente sirve para que en tiempo de ejecución (runtime) se cree nuestro Spring Bean y lo deje dentro del contenedor de beans listo para usarse. Esta descripción la obtuve a nivel de método... nose si aplique también a nivel de clase.
```java
// ...
@Bean
public PasswordEncoder passwordEncoder() {
   return new BCryptPasswordEncoder();
}
// ...
```
**Dentro del controlador**
```java
// ...
@Autowired
private PasswordEncoder passwordEncoder;
// ...
```
> _passwordEncoder_ es del tipo `PasswordEncoder` que es la interfaz de la cual fue declarado nuestro bean. La anotación `@Autowired` para que en tiempo de ejecución en la variable _passwordEncoder_ se inyecte una instancia de una clase que implemente la interfaz `PasswordEncoder` en este caso la instancia que se va a poner es del tipo `BCryptPasswordEncoder`. Una vez inyectado nuestro componente podemos usarlo en nuestro controlador como lo hariamos normalmente.

# recibiendo y respondiendo JSON

## Recibiendo:

https://stackoverflow.com/questions/29313687/trying-to-use-spring-boot-rest-to-read-json-string-from-post
## Respondiendo:

https://stackoverflow.com/questions/44839753/returning-json-object-as-response-in-spring-boot

https://www.baeldung.com/jackson-mapping-dynamic-object
