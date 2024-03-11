# Configurar script de Jmeter básico

## Elementos dentro de nuestro Test plan

![image](https://github.com/jjoselon/Software/assets/20113547/954347cc-ed7f-4751-8663-04aeeb11975a)
### User defined variables
![image](https://github.com/jjoselon/Software/assets/20113547/2452b23a-42df-4c92-b65d-48315bfd6194)
### Thread group #1
![image](https://github.com/jjoselon/Software/assets/20113547/7d95ca7f-7f1e-4f7c-ab65-4b6108c36d5d)
### Thread group #2
![image](https://github.com/jjoselon/Software/assets/20113547/5d7e738b-44fd-48d6-9ee6-daef5986ef3d)
### View Results Tree (Listener #1)
![image](https://github.com/jjoselon/Software/assets/20113547/887819fb-6ffe-4cbb-ab2a-099d63e922aa)
### View Results in Table (Listener #2)
![image](https://github.com/jjoselon/Software/assets/20113547/145d228b-1295-4375-bf38-46598f66467f)

## Test plan resumen de elementos sin configurar
![image](https://github.com/jjoselon/Software/assets/20113547/677e1fa0-277b-4cbb-b239-0ca99c6cd648)

## Configuración de los elementos

### User defined variables
> Este elemento debe configurarse con las variables que se comparten o estarán disponibles para todos los threads del test plan

| Var name      | Value                  |
| ------------- | ---------------------- |
| hostdev       | apisdes.davivienda.loc |
| protocol      | https                  |
| client_id     | CLIENT_SECRET          |
| client_secret | CLIENT_ID              |
| scope         | SCOPE                  |

### Thread group #1 (Para obtener el token de autenticación)
> Este elemento debe configurarse con las propiedades del thread

![image](https://github.com/jjoselon/Software/assets/20113547/acadd19e-e96f-4d1b-b920-a50568cc134a)

Dentro de este thread debe agregarse un elemento HTTP Request para la solicitud del token
![image](https://github.com/jjoselon/Software/assets/20113547/4b25b5b5-2352-479b-a7f2-13265ff3cbed)
Dicho elemento una vez agregado se configura de la siguiente manera
![image](https://github.com/jjoselon/Software/assets/20113547/45c8678f-a7dd-4bd4-bfe2-1ced3cf3bd2c)



