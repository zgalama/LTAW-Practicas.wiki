# Bienvenidos a mi wiki!

![](https://github.com/zgalama/LTAW-Practicas/blob/main/P0/portada.jpg?raw=true)

# Indice
* [Introducción](#Introducción)
* [Práctica 2](#Práctica-2)
  * [Back-end](#Back-end)
  * [Front-end](#Front-end)
  * [Mejoras](#Mejoras)
* [Manual de Usuario](#Manual-de-Usuario)
  
# **Introducción**
En esta práctica vamos a realizar avances de nuestra tienda, incluyendo una base de datos JSON, LogIn, Busqueda Autocompletado, Carrito...  

Debido a que queremos que se utilicen páginas dinámicas para una eficiencia mejor, **se han eliminado los productos de ropa/accesorios** para poder tener una estructura igual a la hora de leer la base de datos y responder con la información que solicite el cliente.

# **Práctica 2**
## **Back-end**

Como ya queremos que hagan diferentes cosas ciertos recursos, ahora se hace un bucle de else-if para poder asignar la funcionalidad correspondiente, como puede ser (sólo se pone un trozo de esta condición):

```javascript
}  else if (req.url.startsWith('/procesar')) { 
        const urlParams = new URLSearchParams(req.url.split('?')[1]);
        const username = urlParams.get('username');
        const password = urlParams.get('password');
        const email = urlParams.get('email'); // Obtener el email si existe

        if (email) { // Si se proporciona un email, es un registro
            // Lógica de registro
            const nuevoUsuario = {
                nombre_usuario: username,
                password: password,
                email: email
            };

```

* Se hacen funciones para leer los archivos aparte, también cuando el codigo es 200 o 400
``` javascript
function code_200(res, data, tipo){
    res.statusCode = 200;         // Código de respuesta
    res.statusMessage = "OK";    // Mensaje asociado al código
    res.setHeader('Content-Type', `${tipo}; charset=utf-8`);
    res.write(data);
    res.end();
}
```

* El último bloque if else es el que nos permite pasar todos los recursos aparte del que estamos personalizando para nuestras acciones:
``` javascript
 } else {
        // Intenta servir como archivo estático
        const filePath = path.join(recurso, req.url);
        leerFichero(filePath, (err,data) => {
            if (err){
                code_404(res);
            }else{
                code_200(res,data,tipo);
            }
        });
    }

``` 

## **Front-end**
Como se ha dicho antes, se han eliminado tres productos para poder hacer páginas dinámicas:   

![foto_main](https://github.com/zgalama/LTAW-Practicas/blob/main/P2/main_ejemplo.jpg)

La página log-in o registro:  

![foto_login](https://github.com/zgalama/LTAW-Practicas/blob/main/P2/login.jpg)
![foto_registro](https://github.com/zgalama/LTAW-Practicas/blob/main/P2/register.jpg)

## **Mejoras**
* Se ha incluido contraseña, al ponerlos en log-in o registro, aparecen ocultos.
* En la página correspondiente a lo anterior, se han añadido toggles para una experiencia de usuario más divertida.

## **Manual de Usuario**
Para poder ejecutar el código de manera correcta deberás cumplir estos requisitos:
1. Instalar Node.js
2. Descargar la carpeta P2.
3. Abrir el archivo *tienda.js* y, en el terminal de esta, ejecutar el siguiente comando: 
``` 
node tienda.js
``` 
4. El servidor correspondiente se habrá abierto, con puerto 9090. En tu navegador tienes que poner como URL:
``` 
http://localhost:9090
``` 
5. ¡Y listo! Disfruta de la tienda, su contenido y su código.

## **Licencias**
![](https://github.com/myTeachingURJC/2023-2024-LTAW/raw/main/Portada/CC_BY-SA_icon.png)

***

Para volver al principio, haz clic [aquí](#Bienvenidos-a-mi-wiki)




