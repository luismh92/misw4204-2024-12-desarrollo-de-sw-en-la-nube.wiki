1. Entorno de Prueba 
 
Infraestructura: 
Servidor Backend: Aplicación Dockerizada corriendo en localhost:8004. 
Base de Datos: PostgreSQL 15 alojada en Docker en localhost:5433. 
Broker de Mensajes: Redis, también en Docker, configurado para interactuar con la aplicación. 
Servidor de Tareas: Celery, gestionado a través de Docker y configurado para ejecutar tareas 
asincrónicas. 
Limitaciones y Características: 
Hardware: Pruebas realizadas en máquinas locales, limitadas por los recursos de la máquina host 
(CPU, memoria). 
Software: Uso de Docker para emular el entorno de producción con configuraciones controladas. 
Red: Conectividad interna a través de Docker, sin exposición a redes externas o internet. 
 
 
2. Criterios de Aceptación 
 
- Objetivos: 
 
Tiempo de Respuesta: El tiempo máximo aceptable por video es de 1 minuto. 
Rendimiento: Capacidad para manejar hasta 50 peticiones simultáneas de carga de videos sin 
degradación significativa del rendimiento. 
Utilización de Recursos: Monitoreo del uso de CPU y memoria para no sobrepasar el 80% de la 
capacidad total durante las pruebas. 
 
- Carga de Prueba: 
 
Número de Peticiones: 200 peticiones de carga de video durante un periodo de prueba de 10 
minutos. 
Usuarios Simultáneos: Incrementar gradualmente de 1 a 50 usuarios activos. 
 
- Aceptación de la Prueba: 
 
Éxito de la Carga: Más del 95% de las peticiones deben completarse exitosamente dentro del 
tiempo de respuesta establecido. 
Errores Permitidos: Menos del 5% de todas las peticiones pueden resultar en errores o fallas. 
Tiempo de Respuesta: 90% de las peticiones deben completarse en menos de 30 segundos. 
 
3. Escenarios de Prueba 
 
Escenario de Carga de Videos: Simulación de múltiples usuarios cargando videos 
simultáneamente. 
Escenario de Procesamiento por Lotes: Pruebas de rendimiento en el procesamiento por lotes y la 
eficiencia del sistema bajo carga. 
 
 
4. Parámetros de Configuración 
 
Herramientas: Uso de Locust para simular la carga de usuarios interactuando con la API. Locust se 
ejecutará localmente en un puerto distinto (ej. 8089) para no interferir con otros servicios. 
Recursos: Asegurar disponibilidad de suficientes recursos en la máquina local para soportar las 
pruebas de carga generadas por Locust. 
 
 
 
5. Escenarios Clave para Pruebas de Carga 
 
Escenario Web: Carga de videos a través de la API, simulando la interacción directa de los usuarios 
con la aplicación. 
Escenario de Procesamiento por Lotes: Monitoreo de la respuesta del sistema al manejar 
múltiples tareas de procesamiento de video en fondo. 
 
6. Herramienta de Pruebas de Carga 
 
Locust será configurado para ejecutar estas pruebas, simulando peticiones a la API desde 
múltiples usuarios para observar el comportamiento y la respuesta del sistema bajo carga. Locust 
no correrá en Docker y se configurará en el puerto 8089.

El documento del plan de análisis se encuentra en el siguiente link

https://uniandes-my.sharepoint.com/:b:/r/personal/cc_pena2_uniandes_edu_co/Documents/Entrega%20Nube/E1%20-%20Plan%20de%20an%C3%A1lisis%20de%20capacidad%20(Grupo15).pdf?csf=1&web=1&e=40q0bf