# Instalación de Laravel
1. Instalar Composer ([link directo](https://getcomposer.org/Composer-Setup.exe) o [link a la documentación de descarga](https://getcomposer.org/download/)).
2. Reiniciamos el ordenador para que se actualize la variable PATH de composer.
3. Ejecutamos el comando `composer global require laravel/installer` para instalar Laravel en el ordenador.
4. Ejecutamos el comando `composer install` sobre la carpeta del projecto para instalar las dependencias del projecto.
5. Ejecutamos el comando `php artisan jwt:secret` para generar la clave privada del projecto y el comando `php artisan key:generate` para generar la clave del projecto.

# Puesta en marcha del projecto
Para poder acceder al servidor es necesario mover el projecto a la carpeta `htdocs` de XAMPP.