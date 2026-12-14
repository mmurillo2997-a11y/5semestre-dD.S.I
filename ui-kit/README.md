
# Design System - Sistema de Rescate y Adopción

## Descripción
Esta biblioteca de componentes UI contiene elementos visuales reutilizables para el Sistema de Gestión de Rescate y Adopción Animal.

Está desarrollada utilizando HTML5 y CSS3 puro, sin frameworks.

## Archivos del proyecto

- index.html: página de demostración de los componentes.
- style.css: contiene los estilos y variables CSS.
- README.md: guía básica de uso.

## Componentes disponibles

### 1. Botones
Se utilizan para realizar acciones dentro del sistema.

- `.btn-primario`: botón para acciones principales.
- `.btn-secundario`: botón para acciones secundarias.
- `.btn-peligro`: botón para acciones que requieren precaución.

### 2. Formularios
Permiten ingresar información de los animales.

- `input`: campo de texto.
- `select`: lista desplegable.

### 3. Tarjetas
La clase `.tarjeta` permite presentar información de los animales rescatados.

### 4. Alertas
Permiten identificar el nivel de urgencia de los casos.

- `.badge-alta`: urgencia alta.
- `.badge-media`: urgencia media.
- `.badge-baja`: urgencia baja.

## Paleta de colores

Los colores se encuentran definidos mediante variables CSS en `:root`.

- Primario: azul.
- Secundario: gris.
- Éxito: verde.
- Error: rojo.
- Advertencia: naranja.

## Uso de los componentes

Para utilizar la biblioteca, se debe vincular el archivo CSS en el documento HTML:

`<link rel="stylesheet" href="style.css">`

Después, se pueden aplicar las clases CSS a los elementos HTML correspondientes.

## Adaptabilidad y accesibilidad

La biblioteca incorpora diseño responsive mediante media queries, etiquetas descriptivas, campos asociados a sus etiquetas y estados de enfoque para facilitar la navegación.

## Tecnologías utilizadas

- HTML5
- CSS3
- Git
- GitHub
