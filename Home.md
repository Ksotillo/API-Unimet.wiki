# Bienvenido a la documentación de API-Unimet!

Actualmente este API obtiene datos de la base de datos de CEDECA, esta información se considera la más relevante que se encuentra sobre la misma. A continuación se listan las rutas y sus parametros necesarios para obtener la información:

## Obtener todos los estudiantes

La ruta `/students` permite obtener los siguientes datos de todos los estudiantes registrados en la base de datos:

*  nombre
*  apellido
*  cedula
*  numero_carnet 
*  fecha_nacimiento
*  nacionalidad
*  email

Se obtiene un arreglo de objetos en formato JSON como se muestra a continuación:
![Obtener todos los estudiantes](https://i.ibb.co/NT2tcTk/image.png)


## Obtener un estudiante por ID (Número de carnet)

La ruta `/students/:id` permite obtener los siguientes datos de el estudiante especificado por parametros:

*  nombre
*  apellido
*  cedula
*  numero_carnet 
*  fecha_nacimiento
*  nacionalidad
*  email

Se obtiene un objeto en formato JSON como se muestra a continuación:
![Obtener un estudiante en especifico](https://i.ibb.co/qYKCZpc/image.png)

Si no existe un estudiante con ese número de carnet se muestra el siguiente error