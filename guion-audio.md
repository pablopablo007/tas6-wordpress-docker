# Guion para el audio (60–90 segundos)

> Léelo en voz alta con calma (unas 170 palabras ≈ 70–80 s). Mejor aún: cámbialo con tus propias palabras, que es lo que pide la tarea.

---

Esta semana aprendí a desplegar WordPress con Docker Compose.

Lo primero fue entender que Docker Compose me permite definir varios contenedores en un solo archivo, el docker-compose.yml, y levantarlos todos con un solo comando: docker compose up -d.

Creé dos servicios. Uno de MySQL, donde configuré la contraseña de root, la base de datos y un usuario propio para WordPress. Y otro de WordPress, al que le pasé esos mismos datos para que se conecte a la base de datos.

Algo que me pareció importante es la red. Al poner los dos servicios en la misma red, WordPress encuentra a MySQL solo con el nombre del servicio, "db", sin necesidad de saber su IP.

También aprendí que los contenedores se pueden borrar en cualquier momento, y por eso usé volúmenes: uno para la base de datos y otro para los archivos de WordPress. Lo comprobé bajando los contenedores y volviéndolos a levantar, y el sitio seguía ahí.

Además usé un healthcheck para que WordPress espere a que MySQL esté listo.

Al final hice la instalación desde el navegador en localhost:8080 y entré al panel de administración.
