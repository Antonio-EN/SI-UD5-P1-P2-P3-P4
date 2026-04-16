# 1. Identificación de interfaces de red
### En cada máquina, muestra las interfaces de red disponibles ejecutando: ip a
![Screenshot del cliente](../images/1.png)

![Screenshot del servidor](../images/2.png)

El comando ip a muestra la configuración de red del sistema. [Documentación oficial](https://man7.org/linux/man-pages/man8/ip.8.html)

En la salida aparecen dos interfaces principales, lo (loopback) que es la interfaz interna del
sistema y enp0s3 que es la interfaz de red principal (la tarjeta de red).

**¿Qué interfaz de red está activa?**

Cliente: La interfaz activa es enp0s3, ya que aparece con el estado UP.
Servidor: La interfaz activa es enp0s3.

**¿Qué dirección IP tiene asignada actualmente?**

Cliente: La dirección IP es 10.0.2.15/24.
Servidor: La IP es 10.0.2.15/24.

**¿Qué dirección MAC tiene la interfaz?**

Cliente: La dirección MAC es 08:00:27:79:d7:fb
Servidor: La MAC es 08:00:27:79:d7:fb.

**¿A qué red pertenece la dirección IP?**

Cliente:Pertenece a la red 10.0.2.0/24.
Servidor: Pertenece a la red 10.0.2.0/24.

# 2. Identificación de la configuración de red

### Muestra nuevamente la configuración IP: ip addr

![Screenshot del cliente](../images/3.png)

![Screenshot del servidor](../images/4.png)

ip addr es lo mismo que ip a.

### Muestra la tabla de rutas del sistema: ip route

![Screenshot del servidor](../images/5.png)

![Screenshot del servidor](../images/6.png)

Default indica que esta es la ruta por defecto, via se refiere a cual va a ser el próximo salto
en envíos unicast, dev es la interfaz de red que se está usando, src 192.168.50.3 .4 es la IP
de la máquina, metric 100 es la prioridad de la ruta a menor número mayor prioridad.
[Documentación oficial](https://man7.org/linux/man-pages/man8/ip-route.8.html)

**¿Qué red local aparece configurada?**

La red local es 192.168.50.0/24.

**¿Qué interfaz se utiliza para acceder a esa red?**

La interfaz es enp0s3.

**¿Existe una puerta de enlace configurada?**

Sí, la puerta de enlace es 192.168.50.1, ya que aparece en la línea default via.

# 3. Configuración del nombre de host

### Consulta el nombre actual del sistema ejecutando: hostname

![Screenshot del servidor](../images/7.png)

![Screenshot del sistema](../images/8.png)

El comando hostname nos da el nombre de la máquina, e indica su identificador en la red.

### Servidor: sudo hostnamectl set-hostname srv01

![Screenshot del servidor](../images/9.png)

### Cliente: sudo hostnamectl set-hostname cli01

![Screenshot del servidor](../images/10.png)

El comando hostnamectl con el parámetro set-hostname establece un nuevo nombre para la máquina. [Documentación oficial](https://man7.org/linux/man-pages/man1/hostnamectl.1.html).

# 4. Configuración de dirección IP estática

### Edita el archivo de configuración de red: sudo nano /etc/netplan/01-netcfg.yaml Configura las direcciones IP según el esquema definido en el escenario.

![Screenshot del servidor](../images/11.png)

En ubuntu server 24 el fichero yaml se llama 50-cloud-init.yaml

![Screenshot del servidor](../images/12.png)

