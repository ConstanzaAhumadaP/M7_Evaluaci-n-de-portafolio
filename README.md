# Proyecto Django: Gestión de Productos (CRUD)

## Descripción
Este proyecto es una aplicación web desarrollada con Django que permite realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) sobre productos en una base de datos.  
Se implementa un modelo de datos Producto** con campos: nombre, precio y cantidad, utilizando el ORM de Django.  
También se incluyen plantillas HTML para la visualización y gestión de los productos.

---

## Tecnologías utilizadas
- Python 3.11+
- Django 4.x
- SQLite (base de datos por defecto)
- HTML (templates)

---

## Estructura del proyecto
producto/
│
├── manage.py
├── producto/ # Configuración del proyecto
│ ├── settings.py
│ └── urls.py
└── app/ # Aplicación principal
├── models.py # Modelos de datos
├── forms.py # Formularios
├── views.py # Vistas (CBV)
├── urls.py # Rutas de la app
└── migrations/ # Migraciones
templates/ # Plantillas HTML
├── producto_list.html
├── producto_form.html
└── producto_confirm_delete.html

## Instalación y ejecución
1. Clonar el repositorio
   bash
   git clone https://github.com/ConstanzaAhumadaP/M5_Evaluaci-n-de-portafolio.git
   cd producto
2. Crear y activar entorno virtual
   python -m venv venv
   macOS/Linux
   source venv/bin/activate
   Windows
   venv\Scripts\activate
3. Instalar dependencias
   pip install django
4. Aplicar migraciones
   python manage.py makemigrations
   python manage.py migrate
5. Crear superusuario
   python manage.py createsuperuser
6. Correr el servidor de desarrollo
   python manage.py runserver
7. Abrir en el navegador
   Lista de productos: http://127.0.0.1:8000/productos/
   Agregar producto: http://127.0.0.1:8000/productos/agregar/
   
## Funcionalidades
Listar productos existentes
Crear nuevos productos
Editar productos existentes
Eliminar productos
Formularios validados con Django
Interfaz sencilla en HTML
Uso del ORM de Django para consultas seguras
Implementación de Class-Based Views (CBV) para simplificar el CRUD

## Flujo de uso
Abrir la lista de productos: productos/
Crear un nuevo producto: productos/agregar/
Editar un producto: productos/<id>/editar/
Eliminar un producto: productos/<id>/eliminar/

## Licencia
Este proyecto está bajo licencia MIT. Puedes usarlo, modificarlo y distribuirlo libremente.



