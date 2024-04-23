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

## **Mejoras**



## **Manual de Usuario**

