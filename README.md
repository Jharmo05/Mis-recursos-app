# 📚 Mis Recursos App

Este repositorio contiene la estructura de base de datos y los datos iniciales para una aplicación web diseñada para que los usuarios lleven un registro de su progreso en series, películas y libros. El proyecto está implementado en **MongoDB** para ofrecer flexibilidad y escalabilidad.

---

## 📂 Archivos del Repositorio

-   `README.md`: Este archivo, que describe el proyecto y las instrucciones de uso.
-   `recursos_del_usuario.json`: Archivo con los documentos de la colección principal `recursos_del_usuario`. Contiene más de 50 registros de ejemplo.
-   `usuarios.json`: Archivo con los documentos de la colección `usuarios`, que representa a los usuarios de la aplicación.

---

## 🚀 Creación y Configuración de la Base de Datos

Sigue estos pasos para crear la base de datos y poblar las colecciones utilizando los archivos `.json` proporcionados.

1.  Asegúrate de tener MongoDB instalado y el servicio en ejecución.

2.  Abre tu terminal y la `mongo shell`, o usa una herramienta como MongoDB Compass.

3.  Crea la base de datos `mis_recursos_db` con el siguiente comando:
    ```bash
    use mis_recursos_db
    ```

4.  Importa los datos de las colecciones desde los archivos `.json` usando los siguientes comandos en la terminal:
    ```bash
    mongoimport --db mis_recursos_db --collection usuarios --file usuarios.json --jsonArray
    mongoimport --db mis_recursos_db --collection recursos_del_usuario --file recursos_del_usuario.json --jsonArray
    ```

