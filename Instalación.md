# Instalación

## Requisitos Previos
Antes de instalar el sistema, asegúrate de tener lo siguiente:

- **Software**:
  - .NET Framework 6.0 o superior.
  - SQL Server 2019 o superior.
  - Visual Studio 2022 (recomendado para desarrollo).
  - Navegador web compatible (Chrome, Firefox, Edge).

- **Hardware**:
  - Procesador de 2 GHz o superior.
  - 4 GB de RAM (8 GB recomendados).
  - 10 GB de espacio en disco.

- **Dependencias**:
  - Entity Framework Core.
  - Bootstrap 5 (para el frontend).

## Pasos de Instalación
Sigue estos pasos para instalar y configurar el sistema:

1. **Clonar el repositorio**:
   - Abre una terminal y ejecuta:
     ```bash
     git clone https://github.com/UPT-FAING-EPIS/proyecto-si982-2024-rec-u3-gestiondocentes_delacruz_vela_web2.git
     ```

2. **Configurar la base de datos**:
   - Abre SQL Server Management Studio (SSMS).
   - Ejecuta el script `database.sql` que se encuentra en la carpeta `Database` del repositorio.
   - Este script creará la base de datos y las tablas necesarias.

3. **Configurar el archivo `appsettings.json`**:
   - Abre el archivo `appsettings.json` en la carpeta del proyecto.
   - Modifica la cadena de conexión para que apunte a tu base de datos:
     ```json
     "ConnectionStrings": {
       "DefaultConnection": "Server=TU_SERVIDOR;Database=SGED;User Id=tu_usuario;Password=tu_contraseña;"
     }
     ```

4. **Ejecutar la aplicación**:
   - Abre el proyecto en Visual Studio 2022.
   - Presiona **F5** para compilar y ejecutar la aplicación.
   - La aplicación se abrirá en tu navegador predeterminado.

5. **Acceder al sistema**:
   - Abre tu navegador y visita `http://localhost:5000`.
   - Inicia sesión con las credenciales del administrador (creadas durante la configuración de la base de datos).

## Páginas de la Wiki
- [Home](Home)
- [Introducción](Introducción)
- [Requerimientos](Requerimientos)
- [Roadmap](Roadmap)
- [Uso](Uso)
- [Contribución](Contribución)
- [Estándares y Normativas](Estandares-y-Normativas)
- [Conclusiones y Recomendaciones](Conclusiones-y-Recomendaciones)