# CIX App - Sistema de Gestión de Servicios

## 📋 Descripción
CIX App es una aplicación web desarrollada en PHP para la gestión y visualización de un catálogo de servicios profesionales. Permite a los usuarios explorar servicios y a los administradores gestionar el contenido mediante un panel CRUD completo.

## 🚀 Tecnologías Utilizadas
- PHP 7.4+
- MySQL
- Bootstrap 5
- Font Awesome 6
- JavaScript Vanilla

## 📁 Estructura del Proyecto
```
cix-app/
├── config/
│   └── database.php          # Configuración de base de datos
├── controllers/
│   └── ServiceController.php # Lógica de negocio
├── public/
│   ├── css/
│   │   └── style.css         # Estilos personalizados
│   ├── js/
│   │   └── main.js           # Funcionalidad JavaScript
│   └── assets/               # Imágenes y recursos
├── views/
│   ├── admin/
│   │   ├── dashboard.php    # Panel de administración
│   │   └── logout.php        # Cerrar sesión
│   ├── partials/
│   │   ├── header.php        # Cabecera común
│   │   └── footer.php        # Pie de página común
│   ├── index.php             # Página de inicio
│   └── servicios.php         # Catálogo de servicios
```

## 🔧 Instalación

1. Asegúrate de tener XAMPP o un servidor PHP+MySQL instalado
2. Ejecuta el script `crear_proyecto.php` desde la terminal:
   ```bash
   php crear_proyecto.php
   ```
3. Accede a la aplicación en tu navegador:
   ```
   http://localhost/cix-app/views/index.php
   ```

## 👤 Acceso Admin

- Usuario: `admin`
- Contraseña: `admin123`
- URL: `http://localhost/cix-app/views/admin/dashboard.php`

## 📝 Características

- Catálogo de servicios con filtrado por categoría y búsqueda
- Panel de administración CRUD completo
- Diseño responsive con Bootstrap 5
- Servicios destacados en la página principal
- Estadísticas en tiempo real en el dashboard