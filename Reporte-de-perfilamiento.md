Pasos a ejecutar

* Iniciar la aplicacion 
* Realizar una navegacion por la aplicacion 
* Navegar por las historias disponibles, para evaluar el rendimiento del procesador, de la ram y consumo de energia.

[Profiler](https://youtu.be/4EvaG_uGVRg)

# Analisis de rendimiento de energia

<img width="1486" alt="image" src="https://github.com/andesleodiego24/vinilos-mobile/assets/124963914/de989483-de4c-43ef-b5ac-0c3254fa2c2c">

Al validar el detalle del consumo de energia de la aplicacion, se puede ver que el consumo de energia unicamente incrementa cuando se realiza alguna operacion, esto significa que los objetos en memoria no estan haciendo desgaste de energia.

# Analisis de rendimiento de memoria
<img width="966" alt="image" src="https://github.com/andesleodiego24/vinilos-mobile/assets/124963914/1822e9cc-b1ee-4805-99b3-e74d304804c0">

Algo que se puede identificar en el comportamiento de la memoria es que el garbage collector, se ejecuta cada cierto tiempo para liberar recursos de memoria, tambien se puede suponer que las imagenes usan el cache para alojarse en la memoria del dispositivo, hasta que el garbage collector libera dichos recursos. Se ve que en un intervalo corto de tiempo, se ejecutaron dos consultas diferentes, junto con el despliegue de su respectivo detalle. En ambos casos se puede ver que el consumo de memoria varia muy poco se puede suponer que es porque la respuesta del backed puede contener mas informacion o simplemente no se a terminado de liberar recursos en memoria. Sin embargo despues de ambas ejecuciones el garbage entra a funcionar. Se puede ver que la aplicacion mantiene un consumo constante de memoria con crecimientos de consumo controlados.

# Analisis de rendimiento de procesador
<img width="1182" alt="image" src="https://github.com/andesleodiego24/vinilos-mobile/assets/124963914/b9631654-7cd1-486c-85f7-276e3470e6c2">
Por ultimo se puede ver que el procesador tiene un comportamiento similar a la memoria, Donde se ve que crece el consumo momentaneo cuando se ejecuta ciertas operaciones. Se puede asumir que los picos de consumo tienen que ver la mescla de ejecucion de operaciones de la aplicacion y el garbage collector

