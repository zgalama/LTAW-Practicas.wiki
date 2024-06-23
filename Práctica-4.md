# Bienvenidos a mi wiki!

![](https://github.com/zgalama/LTAW-Practicas/blob/main/P0/portada.jpg?raw=true)

# Indice
* [Introducción](#Introducción)
* [Práctica 4](#Práctica-4)
  * [Back-end](#Back-end)
  * [Front-end](#Front-end)
  * [Mejoras](#Mejoras)
* [Manual de Usuario](#Manual-de-Usuario)
  
# **Introducción**
En esta práctica vamos a hacer una aplicación mediante Electron.

# **Práctica 4**
## **Back-end**   

Como vamos a centrarnos en la parte de Electron, voy a incluir sólo el código clave de ello.   
En esta parte, es donde declaramos la parte de electron en funcionamiento, ponemos las características de la ventana, lineas para acceso al sistema y que se envíen del parte del server a la interfaz, datos importantes como es el número de usuarios conectados y la IP del chat. 

```javascript
electron.app.on('ready', () => {
    console.log("Evento Ready!");


    //-- Crear la ventana principal de nuestra aplicación
    win = new electron.BrowserWindow({
        width: 600,   //-- Anchura 
        height: 600,  //-- Altura
        icon: path.join(__dirname, 'chat_logo.PNG'), // ´-- Para empaquetar 

        //-- Permitir que la ventana tenga ACCESO AL SISTEMA
        webPreferences: {
          nodeIntegration: true,
          contextIsolation: false
        }
    });

    //-- Cargar interfaz gráfica en HTML
    win.loadFile("index.html");

    //-- Esperar a que la página se cargue y se muestre
    //-- y luego enviar el mensaje al proceso de renderizado para que 
    //-- lo saque por la interfaz gráfica
    win.on('ready-to-show', () => {
    win.webContents.send('numero-usuarios', users_connected);
    win.webContents.send('direccion-ip', dir_ip);
    });

});
```   
Aquí, se envía un mensaje general para todos los clientes. cuando se de al mensaje correspondiente de la app de Electron.

``` javascript
electron.ipcMain.handle('test', (event, message) => {
    console.log(message);
    io.send(message); // -- Se envian el mensaje del server a todos los clientes 
})
```

## **Front-end**

Aquí tenemos un ejemplo de nuestra app Electron:   

![foto_electron](https://github.com/zgalama/LTAW-Practicas/blob/main/P4/electron.jpg)

Para otros funcionamientos, entrar al chat.
## **Mejoras**
* Se muestra más detalles como son Arquitectura, máquina y directorio.

## **Manual de Usuario**
Para poder ejecutar el código de manera correcta deberás cumplir estos requisitos:
1. Instalar diferentes módulos que vamos a necesitar para ello:
* npm i express
* npm i colors
* npm i socket.io
* npm install ip
* npm i electron
2. Descargar la carpeta P4.
3. Ejecutamos en la terminal de esta el siguiente comando: 
``` 
npm start
``` 
4. El servidor se abrirá como una app, copias la URL del chat y lo pegas en tu navegador.
5. ¡Y listo! ¡Disfruta del chat!

## **Licencias**
![](https://github.com/myTeachingURJC/2023-2024-LTAW/raw/main/Portada/CC_BY-SA_icon.png)

***

Para volver al principio, haz clic [aquí](#Bienvenidos-a-mi-wiki)

