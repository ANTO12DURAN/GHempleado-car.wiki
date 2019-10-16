Preparar el entorno de trabajo
Pasos previos:
1.	Instalar samba 
2.	Instalar xming 
3.	Instalar java, en mi caso no lo tenia instalado (necesario para que arranque xming)
4.	Instalar pycharm

Pycharm
Luego de descargar pycharm-comunity usando winscp comparti el adjunto en el escritorio de debian, allí lo descomprimí en /opt/… las indicaciones las saque de esta pagina: 
https://www.jetbrains.com/help/pycharm/installation-guide.html
Creo mi entorno de trabajo en pycharm
$ mkdir /opt/odoo12/odoo/custom-addons # crea el directorio custom-adddons alli tendremos nuestros proyectos
Me posiciono en la dirección /opt/odoo12/odoo/ 
$ python odoo-bin scaffold custom-addons/agenda # crea el modulo agenda 
Configuramos el archive de acceso odoo12.conf
Buscamos addos-path y anexamos la nueva dirección 
$ addons_path = /opt/odoo12/odoo/addons,/opt/odoo12/odoo/custom-addons
Guardamos con ctrl + o
Ahora vamos a la configuración de run, en la casilla superior a la derecha 
+  Python  
Name= el nombre que le queramos colocar. Yo le coloque odoo-bin 
Script path= /opt/odoo12/odoo/odoo-bin
Parameters= --addons-path=/opt/odoo12/odoo/custom-addons --xmlrpc-port 8080 // antes del xmlrpc son dos – (--) 
AGREGAMOS A ESTA DIRECTORIO UN MODULO (si el directorio no tiene modulo no lo reconocera)
Estando en el directorio /opt/odoo12/odoo
$ python odoo-bin scaffold custom-addons/agenda # creamos el modulo agenda en el directorio custom-addons  
NOTA:  Para que el modulo tome el nombre de AGENDA sin el custom-addons, colocar el comando de la siguiente forma 
$ python odoo-bin scaffold agenda ../odoo/custom-addons
Ahora ya puedes ir a tu navegador y tipear la IP:port  ej. http://192.168.1.14:8080
