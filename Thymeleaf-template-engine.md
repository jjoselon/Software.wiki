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


