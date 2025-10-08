# Proyecto: Manejo de Stock de Productos

Este proyecto es una **aplicación web para gestionar productos**, creada con **Python (Flask) como backend** y **HTML/CSS/JS** como frontend. Permite agregar, editar y eliminar productos, mostrando la información en una tabla interactiva.

---

## Estructura de Carpetas

proyecto-stock/
├── static/
│ ├── css/
│ │ └── styles.css
│ └── js/
│ └── main.js
├── templates/
│ └── index.html
├── app.py
└── README.md

yaml
Copiar código

---

## Tecnologías usadas

- **Python** con **Flask**  
- **HTML**  
- **CSS3**  
- **JavaScript** (opcional)

---

## Instalación y ejecución

1. Clonar el repositorio:
```bash
git clone <URL_DEL_REPOSITORIO>
cd proyecto-stock
Crear un entorno virtual (opcional):

bash
Copiar código
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
Instalar dependencias:

bash
Copiar código
pip install Flask
Ejecutar la aplicación:

bash
Copiar código
python app.py
Abrir el navegador en:

cpp
Copiar código
http://127.0.0.1:5000/

 Funcionalidades

Agregar productos con:

ProductosID

Productos

Talla

Color


Precio

Proveedor

Stock

Editar productos existentes (en la versión con modal)

Eliminar productos

Visualización en tabla

 Mejoras futuras

Guardar los productos en una base de datos ( MySQL o PostgreSQL)

Implementar modales para agregar y editar productos

Añadir validaciones y mensajes de éxito/error

Hacer la interfaz para mobile

Usar JavaScript para mejorar la interactividad sin recargar la página
