# Bienvenidos a mi wiki!

![](https://github.com/zgalama/LTAW-Practicas/blob/main/P0/portada.jpg?raw=true)

# Indice
* [Introducción](#Introducción)
* [Práctica 3](#Práctica-3)
  * [Back-end](#Back-end)
  * [Front-end](#Front-end)
  * [Mejoras](#Mejoras)
* [Manual de Usuario](#Manual-de-Usuario)
  
# **Introducción**
En esta práctica vamos a hacer una aplicación WEB Chat, donde se van a conectar varios usuarios en el Navegador con varios detalles como puede ser responder a comandos especiales si lo solicita el cliente (/help,list,hello,date) y sólo lo vera él.

# **Práctica 2**
## **Back-end**
Para el caso de los comandos, hacemos la siguiente función donde se aplican condiciones para conseguir los distintos comandos.  

```javascript
function comandos(msg, socket, nickname) {
    const command = msg.substring(1); // Eliminar el '/' 
    switch (command) {
        case 'help':
            sendToClient(socket, 'Lista de comandos soportados: /help, /list, /hello, /date');
            break;
        case 'list':
            sendToClient(socket, `Número de usuarios: ${num_users}`);
            break;
        case 'hello':
            sendToClient(socket, 'Buenas, espero que todo le vaya bien');
            break;
        case 'date':
            sendToClient(socket, `La fecha actual es: ${new Date().toLocaleDateString()}`);
            break;
        default:
            sendToClient(socket, `Comando desconocido: ${command}`);
    }
}

```

Una de las tantas funciones que se hacen dentro del io.on(), donde tenemos el evento de cuando se desconecta un cliente:   
 
``` javascript
    socket.on('disconnect', function () {
        console.log('** CONEXIÓN TERMINADA **'.red);

        //-- Se resta un usuario al desconectarse
        num_users -= 1;

        const nickname = users[socket.id] || 'Anonimous'; // Si no hay apodo, se pone uno por defecto
        delete users[socket.id]; // Eliminar al usuario desconectado de la lista
        io.emit('userList', Object.values(users)); // Actualizar la lista de usuarios en todos los clientes

        //-- Notificar a todos los clientes que alguien se ha desconectado 
        socket.broadcast.emit('message', `<span style="color: red;">${nickname} se ha desconectado.</span>`);
    });
}
```

## **Front-end**

Aquí tenemos un ejemplo de nuestro chat:   

![foto_main](https://github.com/zgalama/LTAW-Practicas/blob/main/P3/chat_ejemplo.jpg)

Para otros funcionamientos, entrar al chat.
## **Mejoras**
* Se ha  incluido un sonido al enviar el mensaje, el sonido es el del Messenger.
* Permitir poner tu propio username.
* Aparece en el chat cuando alguien escribe o no.
* Mostramos la lista de usuarios conectados.

## **Manual de Usuario**
Para poder ejecutar el código de manera correcta deberás cumplir estos requisitos:
1. Instalar diferentes módulos que vamos a necesitar para ello:
* npm i express
* npm i colors
* npm i socket.io
2. Descargar la carpeta P3.
3. Ejecutamos en la terminal de esta el siguiente comando: 
``` 
node server.js
``` 
4. El servidor correspondiente se habrá abierto, con puerto 9090. En tu navegador tienes que poner como URL:
``` 
http://localhost:9090
``` 
5. ¡Y listo! ¡Disfruta del chat!

## **Licencias**
![](https://github.com/myTeachingURJC/2023-2024-LTAW/raw/main/Portada/CC_BY-SA_icon.png)

***

Para volver al principio, haz clic [aquí](#Bienvenidos-a-mi-wiki)


