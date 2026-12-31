# Amigo invisible

Página para sortear el amigo invisible y mandar a todos el mismo enlace por WhatsApp. Cada persona elige su nombre, confirma y parte un roscón de Reyes para descubrir a quién le regala. Después puede escribir a otro participante sin decir quién es, para pedirle ideas.

Web: https://robertodeloma.github.io/amigo-invisible/

- La página entera está en `index.html`, sin registro. Solo los mensajes anónimos usan una base de datos externa (Firebase).
- El sorteo se guarda solo en el navegador de quien lo organiza.
- El sorteo va dentro del enlace, disimulado pero sin cifrar. Nada impide elegir el nombre de otra persona: funciona con confianza.
- El sorteo solo existe dentro del enlace. Quien entra sin el código del final (`#g-…`) ve un aviso para que abra el enlace del grupo; para sortear hay que pulsar «Quiero organizar un sorteo».
- Cada sorteo muestra un número corto. Si dos personas ven números distintos, no están usando el mismo enlace.

## Mensajes anónimos

- Hay dos pestañas: «Recibidos» y «Enviar anónimo», donde también salen las conversaciones que has empezado.
- Se escribe a una persona para pedirle ideas sobre otra. Quien lo recibe puede contestar, pero no ve quién pregunta.
- El nombre de quien pregunta no se envía. Solo su navegador recuerda qué mensajes son suyos: si cambia de móvil o borra los datos, deja de ver esas conversaciones.
- Los mensajes se guardan cifrados con una clave que sale del enlace del sorteo. Quien tenga el enlace puede leerlos si se empeña.
- Un sorteo nuevo empieza sin mensajes.

### Base de datos

Ya está creada (proyecto `amigo-invisible-d1bde`, en Bélgica). Para usar otra:

1. En https://console.firebase.google.com crea un proyecto (plan gratuito Spark) y, dentro, una **Realtime Database** en modo bloqueado.
2. En la pestaña **Reglas**, pega el contenido de `firebase-rules.json` y publícalo.
3. Copia la dirección de la base de datos en la constante `BD` de `index.html`. Con `BD` vacía, los mensajes no aparecen.
