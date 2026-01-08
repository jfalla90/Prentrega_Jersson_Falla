# Preentrega_Jersson_Falla

Nombre del caso: Curador de Datos Curiosos (Cat Facts). Trigger: Schedule (Programación automática cada día).

Descripción de los nodos:

Módulo Schedule: Inicia el flujo de manera automática en intervalos programados (cada día).

Módulo HTTP (Get Fact): Realiza una petición GET a la API pública de CatFact para obtener un dato aleatorio.

Filtro Condicional: Actúa como un nodo "IF" para filtrar los datos recibidos.

Módulo Gmail: Envía la información final al usuario si pasa el filtro.


Lógica del Condicional: El condicional evalúa la longitud de la cadena de texto (string) recibida de la API. Se decidió que solo pasen los datos con más de 80 caracteres para asegurar que la notificación contenga información detallada y no datos muy breves.


Configuración de Notificación: Se utilizó el conector de Gmail, mapeando la variable fact obtenida de la API directamente en el cuerpo del mensaje.


Buenas prácticas:

Credenciales: Se gestionan de forma segura a través del gestor de conexiones de la plataforma.

Idempotencia: El flujo está diseñado para procesar una sola pieza de información por ejecución.
