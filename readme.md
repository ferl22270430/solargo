Solar Go
"Mini tienda con cliente + admin usando Node.js (Express) y MySQL/MariaDB."

Requisitos:

Node.js 18+
MySQL 8.0 / MariaDB (XAMPP sirve)
(Opcional) MySQL Workbench para abrir diagrama .mwb

1) Crear la Base de Datos

    Los scripts están en db/
    catalogo.sql → crea esquema base (categorías, productos, imágenes)
    ventas.sql → crea ventas (clientes, direcciones, pedidos, items, vista)


-Windows / VS Code (PowerShell/CMD):

    mysql -u root -p < db/catalogo.sql
    mysql -u root -p < db/ventas.sql


-Verificar BD desde consola:
    mysql -u root -p -e "SHOW DATABASES LIKE 'solar_go';"


2) instalar los paquetes a utilizar : 
    npm install express mysql express-myconnection