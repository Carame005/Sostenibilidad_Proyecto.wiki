# RASPBERRY
Si buscas la opción más económica para alojar una página web en una Raspberry Pi, la Raspberry Pi Zero W es una excelente elección. Esta versión ofrece varias ventajas para tu proyecto:

Precio muy asequible: cuesta alrededor de 10,53 euros[5](https://www.xataka.com/seleccion/que-modelo-raspberry-pi-comprar-repaso-a-principales-placas-proyectos-habituales-para-dar-mejor).

Tamaño compacto: ideal para proyectos que requieren poco espacio.

Bajo consumo energético: consume menos que otros modelos, lo que reduce costos a largo plazo[1](https://pedropablomoral.com/raspberrypi/proyectos/servidor-casero/).

Conectividad integrada: incluye Wi-Fi y Bluetooth, eliminando la necesidad de adaptadores adicionales[5](https://www.xataka.com/seleccion/que-modelo-raspberry-pi-comprar-repaso-a-principales-placas-proyectos-habituales-para-dar-mejor).

La Raspberry Pi Zero W es capaz de manejar tareas básicas de servidor web, especialmente para sitios pequeños o de tráfico moderado. Sin embargo, ten en cuenta que su rendimiento es limitado comparado con modelos más potentes[4](https://atareao.es/podcast/elegir-entre-una-raspberry-un-minipc-y-un-vps/).

# CONFIGURACION 

Para configurar tu servidor web, puedes seguir estos pasos:

-Instala un sistema operativo ligero como Raspbian Lite.

-Configura un stack LAMP (Linux, Apache, MySQL, PHP) en la Raspberry[2](https://hipertextual.com/2021/10/servidor-web-raspberry).

-Instala WordPress si deseas un sistema de gestión de contenidos fácil de usar[2](https://hipertextual.com/2021/10/servidor-web-raspberry).

Recuerda que aunque la Raspberry Pi Zero W es la opción más económica, podrías experimentar limitaciones de rendimiento si tu sitio web crece significativamente o recibe mucho tráfico. En ese caso, considera actualizar a un modelo más potente en el futuro.

# INSTALACION
Para usar una Raspberry Pi como servidor para alojar tu página web, sigue estos pasos:

### Configuración inicial

Instala Raspberry Pi OS en tu Raspberry Pi si aún no lo has hecho.

Actualiza el sistema operativo:
```
text
sudo apt update
sudo apt upgrade
```
Instalación del servidor web
Instalar Apache
Ejecuta el siguiente comando:
```
text
sudo apt install apache2
```
Verifica la instalación accediendo a la IP de tu Raspberry Pi desde un navegador.
Instalar PHP (opcional)
Si tu sitio web requiere PHP:
```
text
sudo apt install php libapache2-mod-php
```
Instalar MySQL (opcional)
Para bases de datos:
```
text
sudo apt install mysql-server php-mysql
```
Configuración del servidor
Los archivos de tu sitio web deben colocarse en /var/www/html/.
Para editar archivos, usa un editor como nano:
```
text
sudo nano /var/www/html/index.html
```
Seguridad y acceso
Configura el firewall para permitir conexiones web:
```
text
sudo ufw allow Apache
```
Para acceder desde fuera de tu red local, configura el reenvío de puertos en tu router. 

Recomendaciones adicionales:

-Considera instalar phpMyAdmin para gestionar bases de datos fácilmente.

-Usa una IP estática para tu Raspberry Pi para facilitar el acceso.

-Realiza copias de seguridad regulares de tu sitio web y bases de datos.

-Con estos pasos, tu Raspberry Pi estará lista para funcionar como un servidor web básico. Recuerda que el rendimiento puede ser limitado comparado con servidores más potentes, especialmente para sitios con mucho tráfico1

https://www.luisllamas.es/como-montar-un-servidor-web-apache-en-raspberry-pi/

https://tecnolitas.com/blog/como-instalar-servidor-lamp-en-raspberry-pi/

https://raspberrytips.es/servidor-web-raspberry-pi/