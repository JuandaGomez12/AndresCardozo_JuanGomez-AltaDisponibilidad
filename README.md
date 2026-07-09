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

## Discusión: alta disponibilidad vs recuperación automática
La arquitectura implementada mejora la disponibilidad porque el sistema puede seguir
respondiendo aunque una instancia falle.
Sin embargo, todavía tiene una limitación:
Si una instancia falla, el balanceador deja de enviarle tráfico, pero no crea una nueva instancia
automáticamente.
Para lograr recuperación automática se necesitaría agregar:
Launch Template
Auto Scaling Group
Políticas de reemplazo
Health checks integrados con ELB
Amazon EC2 Auto Scaling puede integrarse con Elastic Load Balancing para que el
Auto Scaling Group use health checks del balanceador y reemplace instancias que se
reporten como no saludables.
En AWS Academy, esta parte puede depender de los permisos disponibles. Por eso,
en este laboratorio se deja como extensión opcional.


# Validación arquitectónica

| Elemento | Función en la arquitectura |
|---|---|
| **EC2 instancia A** | Servidor web que aloja la aplicación y procesa solicitudes recibidas desde el Load Balancer. Representa uno de los nodos disponibles dentro de la arquitectura de alta disponibilidad. |
| **EC2 instancia B** | Servidor web adicional que proporciona redundancia. Permite continuar atendiendo solicitudes cuando la instancia A presenta una falla. |
| **Application Load Balancer** | Punto de entrada para los usuarios. Recibe las solicitudes HTTP y distribuye el tráfico entre las instancias registradas según su estado de salud. |
| **Target Group** | Agrupa las instancias EC2 que reciben tráfico del Load Balancer y define la configuración de comunicación, como protocolo, puerto y health checks. |
| **Health Check** | Mecanismo que verifica periódicamente si las instancias responden correctamente. Permite identificar servidores no disponibles y evitar enviarles tráfico. |
| **Security Group del ALB** | Controla el acceso al Load Balancer permitiendo recibir tráfico HTTP desde Internet y comunicarse con los destinos configurados. |
| **Security Group de EC2** | Protege las instancias permitiendo únicamente el tráfico necesario, como las solicitudes provenientes del Security Group del Load Balancer. |
| **Zonas de disponibilidad** | Permiten distribuir las instancias en diferentes zonas dentro de AWS, reduciendo el riesgo de interrupción por fallas en una única zona y mejorando la disponibilidad del sistema.


# Actividad 4: Propuesta de mejora

A partir de la arquitectura implementada en el laboratorio, una versión preparada para producción requeriría agregar mecanismos adicionales de automatización, seguridad, monitoreo y tolerancia a fallos.

## ¿Cómo agregaría recuperación automática?

Se implementaría un **Auto Scaling Group (ASG)** para administrar las instancias EC2 automáticamente. De esta manera, si una instancia falla o deja de responder a los health checks, AWS podría reemplazarla automáticamente por una nueva instancia saludable. Además, permitiría aumentar o reducir la cantidad de servidores según la demanda de la aplicación.

## ¿Cómo protegería las instancias para que no sean públicas?

Las instancias EC2 se colocarían en **subredes privadas**, eliminando la exposición directa a Internet. El acceso a la aplicación sería únicamente a través del **Application Load Balancer**, ubicado en subredes públicas. Los Security Groups se configurarían siguiendo el principio de mínimo privilegio, permitiendo únicamente las comunicaciones necesarias entre componentes.

## ¿Cómo agregaría HTTPS?

Se configuraría un certificado digital mediante **AWS Certificate Manager (ACM)** y se agregaría un listener HTTPS (puerto 443) en el Application Load Balancer. De esta forma, la comunicación entre los usuarios y la aplicación estaría cifrada, protegiendo la información transmitida.

## ¿Cómo registraría logs y métricas?

Se utilizarían servicios como **Amazon CloudWatch** para recopilar métricas del sistema, monitorear el rendimiento de las instancias, registrar errores y generar alertas cuando ocurra algún problema. También se podrían almacenar logs de la aplicación y del Load Balancer para facilitar el análisis y la solución de incidentes.

## ¿Cómo manejaría despliegues sin caída?

Se implementaría una estrategia de despliegue progresivo, como **Blue/Green Deployment** o **Rolling Deployment**, donde las nuevas versiones se implementan gradualmente mientras la versión actual continúa atendiendo usuarios. Esto permite actualizar la aplicación reduciendo o eliminando tiempos de indisponibilidad.

## ¿Qué componentes agregaría para una base de datos altamente disponible?

Se utilizaría un servicio administrado como **Amazon RDS** con configuración Multi-AZ para mantener una réplica sincronizada en otra zona de disponibilidad. Esto permitiría recuperar la base de datos automáticamente ante fallos de infraestructura y mejorar la disponibilidad del sistema.

## Resumen de la arquitectura mejorada

La arquitectura de producción incluiría:

- Application Load Balancer con HTTPS.
- Auto Scaling Group para recuperación y escalabilidad automática.
- Instancias EC2 en subredes privadas.
- Security Groups con acceso restringido.
- CloudWatch para monitoreo y alertas.
- Despliegues Blue/Green o Rolling.
- Amazon RDS Multi-AZ para una base de datos altamente disponible.

Esta evolución permitiría pasar de una arquitectura básica de alta disponibilidad a una solución más robusta, segura, escalable y preparada para ambientes productivos.


## Diagrama de arquitectura 

![alt text](image-13.png)