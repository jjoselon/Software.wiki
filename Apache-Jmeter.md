# Configurar script de Jmeter básico


> Este documento explica paso a paso la forma más básica de como crear y configurar un script de Jmeter para una API expuesta en Apigee. Los elementos que se configuran aquí son nativos de Jmeter y pueden ser modificables según la necesidad del requerimiento. Esto significa. Agregar/quitar/modificar elementos, usar plug-ins de terceros, etc.
Es necesario seguir al pie de la letra paso por paso y _no usar elementos diferentes_ (plug-ins de terceros) a los que se usan dentro de este documento



## Elementos dentro de nuestro Test plan



 Para empezar es necesario tener un Test Plan vacío



![image](https://github.com/jjoselon/Software/assets/20113547/954347cc-ed7f-4751-8663-04aeeb11975a)

### User defined variables



 Este elemento debe configurarse con las variables que se compartirán estando disponibles para todos los Threads del test plan



![image](https://github.com/jjoselon/Software/assets/20113547/2452b23a-42df-4c92-b65d-48315bfd6194)

### Thread group #1



 Este elemento es para la solicitud del token de autenticación. Una vez ejecutada la petición, si esta fue exitosa el token devuelto en el cuerpo de la respuesta será extraído por `JSON Extractor` y almacenado como una propiedad con `BeanShell PostProcessor` 



![image](https://github.com/jjoselon/Software/assets/20113547/7d95ca7f-7f1e-4f7c-ab65-4b6108c36d5d)

### Thread group #2



 Este elemento es para la solicitud del API. Con el elemento `HTTP Header Manager` configura el encabezado de autorización con el token previamente obtenido en el Thread #1 



![image](https://github.com/jjoselon/Software/assets/20113547/5d7e738b-44fd-48d6-9ee6-daef5986ef3d)

### View Results Tree (Listener #1)

![image](https://github.com/jjoselon/Software/assets/20113547/887819fb-6ffe-4cbb-ab2a-099d63e922aa)

### View Results in Table (Listener #2)

![image](https://github.com/jjoselon/Software/assets/20113547/145d228b-1295-4375-bf38-46598f66467f)



## Test plan resumen de elementos sin configurar

![image](https://github.com/jjoselon/Software/assets/20113547/677e1fa0-277b-4cbb-b239-0ca99c6cd648)



## Configuración de los elementos



### User defined variables



 Agregar la siguiente lista de variables las cuales pueden ser compartidas y usadas en cualquier Thread del test plan. Se pueden agregar más si es necesario.


| Var name      | Value                  |
| ------------- | ---------------------- |
| hostdev       | apisdes.davivienda.loc |
| protocol      | https                  |
| client_id     | CLIENT_SECRET          |
| client_secret | CLIENT_ID              |
| scope         | SCOPE                  |



### Thread group #1 (Para obtener el token de autenticación)

 Este elemento debe configurarse con las propiedades del Thread, 



![image](https://github.com/jjoselon/Software/assets/20113547/acadd19e-e96f-4d1b-b920-a50568cc134a)



 Dentro de este Thread debe agregarse un elemento `HTTP Request` para la solicitud del token



![image](https://github.com/jjoselon/Software/assets/20113547/4b25b5b5-2352-479b-a7f2-13265ff3cbed)



 Dicho elemento una vez agregado se configura de la siguiente manera



![image](https://github.com/jjoselon/Software/assets/20113547/45c8678f-a7dd-4bd4-bfe2-1ced3cf3bd2c)



 Dentro del elemento HTTP Request debe agregarse los elementos `HTTP Header Manager`, `JSON Extractor`, `BeanShell PostProcessor`



![image](https://github.com/jjoselon/Software/assets/20113547/a155e820-d060-4ae6-94ef-d5b41709ce60)

![image](https://github.com/jjoselon/Software/assets/20113547/98313cfa-f625-4c66-9138-9c8b50ee1b2f)

![image](https://github.com/jjoselon/Software/assets/20113547/62fb0c90-9b16-42f9-8ef8-b3b7d7ce5b66)

![image](https://github.com/jjoselon/Software/assets/20113547/499e9640-2691-45e7-b856-11ce4ccb3e74)

![image](https://github.com/jjoselon/Software/assets/20113547/5afd5562-ebe7-4caa-a310-1f43b0748e52)

![image](https://github.com/jjoselon/Software/assets/20113547/5dda31d4-9058-423b-8a89-a5b27e26dfa6)



### Thread group #2 (Para llamar la API una vez el token sea obtenido)

Este elemento debe configurarse con las propiedades del Thread. Más información de como configurar un Thread Group: https://dzone.com/articles/jmeter-ramp-up-the-ultimate-guide



![image](https://github.com/jjoselon/Software/assets/20113547/e01422ac-0076-4002-aae9-3f48f1701f81)



 Dentro de este Thread debe agregarse un elemento `HTTP Request` para la solicitud del API



![image](https://github.com/jjoselon/Software/assets/20113547/933062f9-b93e-4cf4-a1da-ae0d93fa933e)



Dentro del elemento HTTP Request debe agregarse el elemento `HTTP Header Manager`



![image](https://github.com/jjoselon/Software/assets/20113547/e78709d4-71aa-43fe-917e-581c960f0fd9)





### Resumen de jerarquía de elementos

 Es necesario marcar la opción de “Run Thread Groups consecutively”. **Nota**: Puede cambiar el nombre de los elementos para entender su uso



![image](https://github.com/jjoselon/Software/assets/20113547/63f743ef-4b8b-4aea-b125-648b98b6dd7f)

## Certificados SSL cliente

Antes de ejecutar el test plan debe tener el archivo `.p12`. Las instrucciones para generarlo [Generar un archivo .p12](https://stackoverflow.com/questions/68832952/need-a-little-help-to-generate-p12-cert/77916362#77916362) y luego de eso cargarlo en la UI de Jmeter desde la opción **SSL manager**

![image](https://github.com/jjoselon/Software/assets/20113547/5adeb49e-664e-4f6c-8945-7f8ae9e2fe31)

## Ejecutar test plan

Para ejecutar el test plan, pulsa el botón **Start**. Una vez ejecutado podremos ver los resultados en los listeners `View Results Tree` y `View Results Table` de cada uno de los “Samplers” (Peticiones) que Jmeter envío. Exitosos o fallidos, así como sus propiedades (Encabezados, Cookies, etc)

![image](https://github.com/jjoselon/Software/assets/20113547/812b1bc0-d408-4b2d-ae6b-7496c18749b9)

## Enlaces de interés

* https://dzone.com/articles/jmeter-ramp-up-the-ultimate-guide
* https://misovirtual.virtual.uniandes.edu.co/codelabs/tutorial-pruebas-estres/index.html?index=..%2F..software-en-la-nube#6
* https://nksistemas.com/como-generar-un-archivo-p12-con-openssl/
* https://www.blazemeter.com/blog/quick-guide-jmeter-preprocessors
* https://www.blazemeter.com/blog/what-is-throughput-in-jmeter
* https://www.blazemeter.com/blog/jmeter-plugins-manager
* https://jmeter-plugins.org/wiki/GraphsGeneratorListener/