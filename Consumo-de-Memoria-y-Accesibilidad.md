## Mejoras del uso de Memoria

### Gestión de Caché y uso eficiente de recursos
- Uso de la biblioteca Glide para cargar y almacenar en caché imágenes, la cual incluye igualmente lazy loading.
<img width="702" alt="image" src="https://github.com/andesleodiego24/vinilos-mobile/assets/124963914/a2b59d2d-c2b6-4e24-8325-958812bfcc2b">

### Procesos en segundo plano
- Uso de corutinas de Android para las peticiones al backend, evitando el bloqueo del hilo principal, lo cual a su vez reduce el riesgo de sufrir de erroes ANR.
<img width="934" alt="image" src="https://github.com/andesleodiego24/vinilos-mobile/assets/124963914/e387f06a-ddb3-4925-8537-a6cb2519d1d4">

### Optimización de Operaciones en el Hilo Principal
- Al aplicar la arquitectura MVVM y los patrones adaptador y repositorio, se dividen las tareas y trozos pequeños de codigo que ayudan a mantener las responsividad de la aplicación, ademas de incrementar su mantenibilidad.


## Accesibilidad
- Texto alternativo para recursos visuales.
- Revisión de la navegación y la interacción y asegurar que sean claras y coherentes.
- Ajustar el tamaño del texto para facilitar la lectura.
- Aseguramiento de un buen contraste entre el texto y el fondo.