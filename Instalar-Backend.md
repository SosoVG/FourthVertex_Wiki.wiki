# Instalación de Laravel
1. Instalar Composer ([link directo](https://getcomposer.org/Composer-Setup.exe) o [link a la documentación de descarga](https://getcomposer.org/download/)).
2. Reiniciamos el ordenador para que se actualize la variable PATH de composer.
3. Ejecutamos el comando `composer global require laravel/installer` para instalar Laravel en el ordenador.
4. Ejecutamos el comando `composer install` sobre la carpeta del projecto para instalar las dependencias del projecto.

# Puesta en marcha del projecto
Para poder acceder al servidor es necesario mover el projecto a la carpeta `htdocs` de XAMPP.
1. Renombrar el archivo `.env.example` situado en la carpeta del projecto de Laravel por `.env`.
2. En el archivo `.env` sustituir `DB_DATABASE=homestead` por `DB_DATABASE=fourth_vertex`, `DB_USERNAME=homestead` por `DB_USERNAME=root` y `DB_PASSWORD=secret` por `DB_PASSWORD=` (en caso de tener una configuración modificada de mysql, sustituir los valores por los de nuestra configuración).
3. Ejecutamos el comando `php artisan jwt:secret` para generar la clave privada del projecto y el comando `php artisan key:generate` para generar la clave del projecto.
4. Es necesario crear un nuevo host virtual en XAMPP, para ello vamos a `{carpeta de instalacion de xampp}\apache\conf\extra\httpd-vhosts.conf` y añadimos:
```
<VirtualHost *:80>
    DocumentRoot "C:\xampp\htdocs\fourth_vertex\public"
    <Directory "C:\xampp\htdocs\fourth_vertex\laravel">
	Options Indexes FollowSymLinks
	AllowOverride All
	Require all granted
    </Directory>
</VirtualHost>
```
*Recordar sustituir `C:\xampp` por la carpeta de instalación local*

---
5. Debido al tamaño de los archivos que van a ser subido (modelos y imagenes). Es necesario incrementar el tamaño de subida máxima, para ello vamos a incrementar los parametros en `php.ini` de xampp:
```
memory_limit = 512M
upload_max_filesize = 512M
``` 
7. Para el sistema de archivos de Laravel, es necesario ejecutar el comando `php artisan storage:link` en la carpeta de servidor.
8. Para poder descargarse archivos es necesario habilitar archivos zip en el servidor, para ello vamos a descargarnos `php-zip.dll` [link](https://windows.php.net/downloads/pecl/releases/zip/1.12.4/php_zip-1.12.4-5.3-nts-vc9-x86.zip) y meterlo en la carpeta de `{carpeta de instalación de xampp}\php\ext`. Por último, lo activamos añadiendo a php.ini de xampp `extension=php_zip.dll` y reiniciamos xampp.

# La base de datos
1. Ejecutar el script de SQL `CREATE DATABASE fourth_vertex;`.
2. Ejecutar el comando `php artisan migrate` sobre el projecto de Laravel.