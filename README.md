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


## ACtividades

# Actividad 1: análisis del balanceo

### ¿Qué instancia respondió primero?

La primera respuesta fue generada por la **instancia A**.

### ¿El balanceador alternó entre ambas instancias?

Sí. El **Application Load Balancer (ALB)** distribuyó las solicitudes entre las instancias A y B, demostrando el funcionamiento del balanceo de carga.

### ¿Qué información permite confirmar que hay más de una instancia activa?

La página web muestra información como el **nombre de la instancia**, el **Instance ID** y la **Availability Zone**, lo que permite identificar cuál instancia respondió a cada solicitud y comprobar que ambas se encuentran activas.

### ¿Qué papel cumple el Target Group?

El **Target Group** agrupa las instancias EC2 registradas y permite que el **Application Load Balancer** dirija las solicitudes únicamente hacia las instancias disponibles y saludables.

### ¿Qué papel cumplen los health checks?

Los **health checks** verifican periódicamente el estado de las instancias. Si una instancia deja de responder correctamente, el balanceador deja de enviarle tráfico y redirige las solicitudes a las instancias que permanecen saludables.

### ¿Por qué el usuario no necesita conocer las IP públicas de las instancias?

Porque el usuario accede únicamente al **DNS del Application Load Balancer**. El balanceador se encarga de distribuir automáticamente las solicitudes entre las instancias disponibles, sin que el usuario necesite conocer las direcciones IP de cada servidor.



# Simulación de falla

verificando que paro una isntancia:

![alt text](image-11.png)


Y ahora solo la isntancia b es la que responde, ya que apagamos la a.

![alt text](image-12.png)


# Actividad 2: Análisis de falla

### ¿Qué ocurrió cuando se detuvo la instancia A?

Cuando la instancia A dejó de estar disponible, los **health checks** del Load Balancer detectaron que ya no respondía correctamente. Como resultado, la instancia fue marcada como no saludable y dejó de recibir nuevas solicitudes.

### ¿El sistema completo dejó de estar disponible?

No. El sistema continuó funcionando porque la instancia B permanecía activa y saludable. El Load Balancer pudo seguir atendiendo las solicitudes utilizando la instancia disponible, demostrando la capacidad de recuperación de la arquitectura.

### ¿Qué hizo el Load Balancer cuando detectó la falla?

Cuando detectó que la instancia A no superaba los **health checks**, el Load Balancer dejó de enviarle tráfico y redirigió las solicitudes hacia la instancia B, que continuaba funcionando correctamente.

### ¿Qué diferencia habría si solo existiera una instancia?

Si la arquitectura tuviera únicamente una instancia, esa instancia representaría un único punto de falla. Al detenerse o presentar problemas, la aplicación quedaría fuera de servicio, perdiendo disponibilidad y capacidad de recuperación.

### ¿Qué atributo de calidad mejora esta arquitectura?

Esta arquitectura mejora principalmente el atributo de **alta disponibilidad**, ya que incorpora redundancia y permite que el sistema continúe operativo incluso cuando uno de sus componentes presenta una falla.


# Actividad 3: Análisis de recuperación

### ¿Qué ocurrió cuando la instancia A volvió a estar saludable?

Cuando la instancia A volvió a responder correctamente a los **health checks**, el Load Balancer detectó que la instancia estaba disponible nuevamente y la incorporó al grupo de destinos activos.

### ¿El balanceador volvió a enviarle tráfico?

Sí. Después de que la instancia A recuperó su estado saludable, el **Application Load Balancer** volvió a distribuir solicitudes entre ambas instancias, permitiendo nuevamente el balanceo de carga.

### ¿Por qué es importante que la recuperación sea automática desde el punto de vista del usuario?

Porque permite mantener la disponibilidad del servicio sin que el usuario tenga que realizar ninguna acción ni notar los cambios internos de la infraestructura. La recuperación automática reduce las interrupciones y mejora la experiencia del usuario final.

### ¿Qué limitaciones tiene esta arquitectura si la instancia no se reinicia manualmente?

Una limitación es que esta arquitectura no reemplaza automáticamente una instancia que queda completamente fuera de servicio. Si una instancia falla de manera permanente, sería necesario recuperarla manualmente o implementar servicios adicionales como **Auto Scaling** para crear nuevas instancias automáticamente.

