# [Mathf.Clamp](https://docs.unity3d.com/ScriptReference/Mathf.Clamp.html)

Restringe el valor dado (`value`) entre los valores minimo (`min`) y maximo (`max`). 

- Retorna el valor dado (`value`) si este esta dentro del rango maximo (`max`) y minimo (`min`). CORRECTO
- Retorna el valor minimo (`min`) si el valor dado (`value`) es menor que el valor minimo (`min`). CORRECTO
- Retorna el valor maximo (`max`) si el valor dado (`value`) es mas grande que el valor maximo (`max`). CORRECTO

Usamos `Mathf.Clamp` para restringir un valor a un rango que es definido por los valores minimo y maximo