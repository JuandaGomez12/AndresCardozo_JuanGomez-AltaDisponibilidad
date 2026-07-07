# AndresCardozo_JuanGomez-AltaDisponibilidad

## Integrantes
- Andres Cardozo
- Juan d Gomez


# Introduccion
En los sistemas modernos no basta con desplegar una aplicación en un único servidor.
Si ese servidor falla, el sistema completo queda fuera de servicio. La alta disponibilidad
busca reducir ese riesgo mediante redundancia, balanceo de carga, detección de fallos
y distribución de componentes en varias zonas de disponibilidad.

# Teoria
La alta disponibilidad es la capacidad de un sistema para mantenerse operativo incluso
cuando alguno de sus componentes falla.

Un sistema con una sola instancia tiene un punto único de falla:

Usuario

↓
 
Servidor único

Si ese servidor falla, el sistema queda indisponible.
Una arquitectura de alta disponibilidad introduce redundancia:

Usuario

 ↓

Balanceador de carga

 ↓

Servidor A Servidor B

Si el Servidor A falla, el balanceador puede enviar tráfico al Servidor B


La disponibilidad responde a la pregunta:
¿El sistema sigue funcionando si algo falla?

La escalabilidad responde a la pregunta:
¿El sistema puede atender más carga si aumenta la demanda?

Una arquitectura puede ser escalable, pero no altamente disponible si todos sus
componentes están en una sola zona de disponibilidad. También puede ser altamente
disponible, pero no escalar automáticamente si no se configura Auto Scaling.

Un balanceador de carga recibe solicitudes de los usuarios y las distribuye entre varios
servidores.

Un Target Group es un grupo de destinos a los cuales el balanceador enviará tráfico.
Los Target Groups permiten registrar targets, como instancias EC2, usando un
protocolo y puerto específico. También permiten configurar health checks para validar
el estado de los targets.

Un health check es una verificación periódica que realiza el balanceador para saber si
una instancia puede recibir tráfico.


![alt text](image.png)
## Paso a Paso

### Crear Security Groups

![alt text](image-1.png)

### Crear instancias EC2

![alt text](image-2.png)



### Verificar las instancias

![alt text](image-3.png)

![alt text](image-4.png)


### Crear el Target Group

![alt text](image-5.png)

### Crear el Application Load Balancer

![alt text](image-6.png)

### Verificar el estado de los targets

![alt text](image-7.png)

### Probar el Load Balancer

![alt text](image-8.png)


algunas veces da con isntancia a o b.

![alt text](image-9.png)

![alt text](image-10.png)


