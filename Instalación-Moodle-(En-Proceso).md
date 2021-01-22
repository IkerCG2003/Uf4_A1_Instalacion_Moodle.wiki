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

![Versión más reciente de Moodle](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/moodle%20downloads.png)

En la siguiente ventana que nos aparece, veremos que hay dos enlaces: uno para Windows y otro para MAC. Como estamos utilizando Windows, vamos a hacer clic en el enlace de Moodle para Windows. 
Además de esos enlaces, veremos dos archivos para descargar Moodle en un Host. Con eso no vamos a hacer nada ya que la instalación la vamos a hacer en local.

![Descarga Moodle](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/descarga%20moodle.png)

Una vez hayamos elegido el sistema operativo en el que vamos a descargar Moodle (Windows en nuestro caso), clicamos en el enlace. Nos redirige a una pestaña para descargar Moodle en la versión que queramos. Como hemos dicho, elegiremos la más reciente (la 4.0 en la fecha a la que se ha hecho esta documentación).

![Versión Moodle](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/version%20moodle.png)

Y clicamos en descargar. Una vez descargada, vamos a crear una carpeta llamada Moodle (opcional, pero así queda mas organizado), metemos ahí el archivo recién descargado, y lo descomprimimos.

![Moodle Descomprimido](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/moodle%20descomprimido.png)

Una vez descargado y descomprimido, lo vamos a ejecutar haciendo doble clic. Se nos abrirá un terminal en el que se irán cargando una serie de procesos. Será necesario que tenga una serie de permisos, si os salta un aviso diciendo si quieres darle permisos, acéptalo, si no salta ninguno es que ya los tiene.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/Terminal%20Moodle.png)

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/Permisos%20Moodle.png)

Una vez hecho esto, tendremos que ir a un navegador. Como estamos trabajando en local, en cualquier navegador escribiremos: localhost y pulsaremos enter.
Si todo ha ido bien nos aparecerá la siguiente pestaña:

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/localhost%20moodle.png)

A partir de aquí tenemos que configurar Moodle y crear una base de datos. Lo primero que tenemos que hacer es seleccionar un idioma, nosotros escogeremos Español Internacional porque es el que usamos donde vivimos.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/idioma%20localhost.png)

Ahora vamos a escoger donde queremos que se instale Moodle y la dirección web que queramos que tenga para acceder a él. Lo vamos a dejar tal y como viene por defecto.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/localhost%20web%20%2B%20directorio.png)

Ahora vamos a ajustar la base de datos, como usuario vamos a dejar Root, que es el que viene por defecto y el campo de Contraseña vacío. El resto se puede configurar libremente. Nosotros lo vamos a dejar tal y como viene por defecto nuevamente.

![](https://github.com/IkerCG2003/Uf4_A1_Instalacion_Moodle/blob/main/ajustes%20base%20de%20datos.png)

En los siguientes pasos, vamos a darle a "Continuar" hasta que se ejecute la instalación.
