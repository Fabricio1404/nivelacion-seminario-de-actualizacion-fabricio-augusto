# Sitio Web Simple con JavaScript y Node.js

## Descripción

Este proyecto consiste en el desarrollo de un **sitio web simple** que permite interactuar con el usuario mediante una **caja de texto** y un **botón para cambiar colores**.
La aplicación fue desarrollada utilizando **HTML, CSS y JavaScript**, y se ejecuta mediante un **servidor web con Node.js y Express**.


## Funcionalidades

El sitio web incluye las siguientes funcionalidades:

### 1. Caja de texto

* El usuario puede escribir cualquier texto en una caja de texto.
* Cuando el usuario presiona la tecla **Enter**, el sistema muestra una **ventana emergente (alert)** con el texto que fue ingresado.

### 2. Botón para cambiar colores

Debajo de la caja de texto existe un botón que permite cambiar los colores del sitio.

Cada vez que el usuario hace **click en el botón**, se alterna entre los siguientes estados:

1. Fondo **blanco** con texto **negro**
2. Fondo **negro** con texto **blanco**
3. Fondo **celeste** con texto **rojo**

---

## Tecnologías utilizadas

* **HTML**
* **CSS**
* **JavaScript**
* **Node.js**
* **Express**

---

## Estructura del proyecto

```
proyecto
│
├── app.js
│
└── public
    └── index.html
```

* **app.js** → servidor web creado con Node.js y Express.
* **public/index.html** → página web que contiene el HTML, CSS y JavaScript.

---

## Instalación y ejecución

1. Abrir una terminal en la carpeta del proyecto.

2. Instalar las dependencias:

```
npm install express
```

3. Ejecutar el servidor:

```
node app.js
```

4. Abrir el navegador y acceder a:

```
http://localhost:3000
```

---

## Autor

Fabricio Augusto
Seminario de Actualización II
