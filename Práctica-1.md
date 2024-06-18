# Bienvenidos a mi wiki!

![](https://github.com/zgalama/LTAW-Practicas/blob/main/P0/portada.jpg?raw=true)

# Indice
* [Introducción](#Introducción)
* [Práctica 1](#Práctica-1)
  * [Back-end](#Back-end)
  * [Front-end](#Front-end)
  * [Mejoras](#Mejoras)
* [Manual de Usuario](#Manual-de-Usuario)
  
# **Introducción**
En esta práctica vamos a realizar aplicación web que sea una tienda on-line, donde se pide que mediante un servidor web se envien los datos al usuario que lo solicite.

Para ello, se ha desarrollado una tienda on-line de **Merchandising** de la cantante *Rosalia*.
Que la disfrutes.

# **Práctica 1**
## **Back-end**
Para la ejecución de nuestro servidor vamos a hacerlo de forma asíncrona, vamos a desglosar las partes claves:  
* Importación de los módulos
```javascript
const http = require('http');
const fs = require('fs');
const path = require('path');
```

* **If-else** para poder cambiar de página en página
``` javascript
    if (dir.pathname === '/') {
        pagina = page;
    } else if (dir.pathname === '/index.html') {
        pagina = page;
    } else if (dir.pathname === '/art1.html') {
        pagina = art1;
    } else if (dir.pathname === '/art2.html') {
        pagina = art2;
    } else if (dir.pathname === '/art3.html') {
        pagina = art3;
    } else {
        pagina = page_error;
    }
```
* Una constante donde podemos distinguir los distintos recursos solicitados
``` javascript
    const tipo = {
        'jpg' : 'image/jpg',
        'jpeg' : 'image/jpeg',
        'html': 'text/html',
        'css' : 'text/css',
        'avif' : 'image/avif',
        'gif' : 'image/gif'
    };
``` 

## **Front-end**
Aquí, se puede observar la página con 6 tipos de artículos. Se va a seccionar en 2, uno de discografía y otro de ropa.   

![tienda](https://github.com/zgalama/LTAW-Practicas/blob/main/P1/tienda.jpg)   

Dentro de cada página, vamos a tener el artículo con varias especificaciones a la hora de agregar a carrito y de información.
En esta práctica, los botones no estarán operativos al ser un avance de siguientes prácticas, sólo van a estar de modo estético.   

![ejemplo](https://github.com/zgalama/LTAW-Practicas/blob/main/P1/producto_ejemplo.jpg)   

Cuando nos equivoquemos en la URL, saltará la página de error:  

![error](https://github.com/zgalama/LTAW-Practicas/blob/main/P1/error_pagina_ejemplo.jpg)


## **Mejoras**

Las mejoras de esta página como tal son más estéticas que funcionales, se incluyen botones, secciones... Las cuales van a tener utilidad en próximas prácticas.
También incluye un fav.ico.

## **Manual de Usuario**
Para poder ejecutar el código de manera correcta deberás cumplir estos requisitos:
1. Instalar Node.js
2. Descargar la carpeta P1.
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




