Pre-entrega: Notificador de Datos Curiosos 
Trigger: Reloj (Schedule) configurado para activarse una vez al día.
Descripción de nodos: 
Schedule: Inicia el flujo automáticamente 
HTTP: Pide un dato al azar a la API de CatFacts.
Filtro (IF): Decide si el mensaje es apto para enviarse.
Gmail: Manda el correo con el dato obtenido.
Lógica del condicional: Evalúa que el texto tenga más de 80 letras para que la información sea completa e interesante.
Configuración de notificación: Se conectó el campo de texto de la API directamente al cuerpo del mail en Gmail.
Buenas prácticas: Las contraseñas están protegidas en el gestor de conexiones y el flujo procesa un solo dato por vez para evitar fallos.
