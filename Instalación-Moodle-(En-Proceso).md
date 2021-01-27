# Instalación Moodle

## Tarea Previa de Comprobación

**Requisitos para instalar Moodle**

Para hacer funcionar Moodle, el hardware de la máquina ha de tener:
* 200 MB de disco duro.
* Un procesador de 2Ghz
* Como mínimo 512 MB de almacenamiento. 1 GB es lo más recomendado, y 8 GB para un gran servidor.

Para poder trabajar necesita una base de datos:

![Base de datos Moodle](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/bases%20de%20datos%20moodle.png)

Para no tener que instalarlo todo, vamos a utilizar XAMPP. En el siguiente enlace hay un tutorial para instalarlo:
https://github.com/IkerCG2003/MP08_WordPress/wiki/Manual-WordPress-XAMPP

## Cómo instalar Moodle
Lo primero que tenemos que hacer, es ir a la página oficial de Moodle: https://download.moodle.org/. Luego nos descargaremos la versión más reciente. A día de hoy (22/01/2021) es la versión 4.0, si hay una versión más reciente más adelante, se ha de descargar esa.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/pagina%20de%20descarga%20moodle.png)

Una vez descargado, lo descomprimimos y lo metemos en el directorio htdocs que esta dentro de C:/XAMPP/htdocs.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/directorio%20moodle.png)

Para crear una base de datos, escribimos en cualquier navegador: localhost. Nos redirige a la pestaña oficial de XAMPP. Ahora clicaremos en PhpMyAdmin para crear una base de datos.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/phpmyadmin.png)

Después de haber clicado ahí, iremos a la página de PhpMyAdmin, para crear una base de datos, clicamos en "Nueva" y le pondremos un nombre.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/moodleiker.png)

Para acceder a la configuración, vamos a cualquier navegador y ponemos: localhost/*nombredenuestromoodle* (en mi caso se llama moodleuf4a1).

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/ruta%20moodle.png)

A partir de aquí tenemos que configurar Moodle. Lo primero que tenemos que hacer es seleccionar un idioma, nosotros escogeremos Español Internacional porque es el que usamos donde vivimos.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/idioma%20localhost.png)

Ahora vamos a escoger donde queremos que se instale Moodle y la dirección web que queramos que tenga para acceder a él. Lo vamos a dejar tal y como viene por defecto.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/direccion%20web.png)

Lo siguiente es seleccionar el controlador de la base de datos. Nosotros vamos a usar MariaDB. Pero se puede escoger cualquiera.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/controlador.png)

Y tenemos que llenar los campos que nos pide. Nosotros lo rellenaremos de la siguiente forma: 

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/moodle%20base%20datos.png)

En la próxima pestaña nos aparecerá una comprobación para ver si hay algún tipo de error, si lo hay tendremos que arreglarlo, si no lo hay, clicamos en instalar.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/comprobacion1.png)

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/comprobacion2.png)

Clicamos en continuar y se instalará.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/instalacion2.png)

**PUEDE TOMAR UNOS MINUTOS**

Una vez instalada, tendremos que rellenar una serie de campos para poder acceder. 

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/datos%20moodle.png)

Después de eso, tendremos que personalizarla, esto es a elección de cada uno. Una vez rellenemos los datos, clicamos en continuar y se iniciará la instalación. Una vez instalado nos pedirá que iniciemos sesión con nuestro usuario y contraseña. Una vez hecho esto ya podremos acceder.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/iniciar%20sesion.png)

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/moodle%20instalado.png)

Y listo, ya estaría instalado.

### Errores comunes que suelen aparecer

**La extensión Intl es necesaria en Moodle 3.4 en adelante**

Lo que hay que hacer para que solucionar el error, es entrar en XAMPP, clicar en la configuración de Apache y entrar en "PHP.ini".

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/php%20ini.png)

Se nos abrirá un Bloc de Notas. Para facilitarnos la búsqueda de lo que tenemos que cambiar, clicamos en Edición>Búsqueda y escribimos intl.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/buscar%20intl.png)

Esto hará que se nos marque  todo lo que coincide con la búsqueda. Ahora tenemos que buscar la línea: ;extension=intl. Lo que hay que hacer es quitar el punto y la coma ( **_;_**). Y guardar.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/intl%20configurado.png)

Hecho esto, el error ya estaría solucionado.

### **FIN**


