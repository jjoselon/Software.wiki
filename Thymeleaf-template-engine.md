# Text Directives
```html
<html>
   <h1>Welcome</h1>
   <h1 th:text="${var1}"></h1>
   <h1 th:text="'Hello' + ${var1}"></h1> <!-- concat example-->
</html>
```

# Loop expressions/directives
```java
// ...
List<String> empleos = new LinkedList<String>();
empleos.add("Ingeniero sistemas");
empleos.add("Auxiliar de contabilidad");
empleos.add("Vendedor");

model.addAttribute("empleos", empleos);

// ...
```

```html
<ol>
   <li th:each="tmpEmp:${empleos}" th:text="${tmpEmp}"></li>
</ol>

```

# Elvis operator (?:) (Operador ternario)

```html
<h1 th:text="${user.status == 1} ? 'ACTIVE' : 'INACTIVE'"></h1>
```

# Condicionals

```html
<span th:if="${alumno.genero == 'F'}"> FEMENINO </span>
<span th:unless="${alumno.genero == 'F'}"> MASCULINO </span>
```

# URLs

```html
<!-- Relativas al contextPath directorio raiz (root) -->
<!-- Recursos estáticos deben guardarse en el directorio src/main/resources/static -->
<!-- Las Urls relativas al context path deben iniciar con "/" -->
<!-- @see https://www.udemy.com/course/spring-framework-desarrollo-web-spring-mvc/learn/lecture/17181158#overview -->
<link th:href="@{/css/estilos.css}" rel="stylesheet">
<script th:src="@{/js/file.js}"></script>
<img th:src="@{/images/foto.png}"></script>
<!-- Query string url example Used with @RequestParam annotation -->
<a th:href="@{/vacante/view(id=${vacanteId})}">Link</a> <!-- vacante/view?id=1 -->
```

# Variables inside expressions
```html
<!-- variable from model {model.var1} -->
<img th:src="@{images/{var1}(var1=${model.var1})}"/>
<!-- variable with static content -->
<img th:src="@{images/{var1}(var1=${model.var1} + '.png')}"/>
```

# Encode HTML code
```html
<p th:utext=${model.var}></p> <!-- unescaped text -->
```

