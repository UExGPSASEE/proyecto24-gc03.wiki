# 1️⃣ Primer Sprint

Al comenzar el sprint, el primer paso fue reunirnos para detallar el primer sprint durante el **sprint planning**. 

## Sprint Planning

En esta reunión, en primer lugar, se organizó la estructura de repositorios que seguiría el proyecto, decidiéndose que se crearía un repositorio privado para cada microservicio, y este repositorio público el cual nos fue asignado, se mantendría para llevar a cabo aquí la documentación del proyecto. 

Por lo tanto, se procedió a crear los repositorios privados y a insertar en cada uno de ellos el código generado, el cual sería la base de nuestro desarrollo. 

Luego, definimos las subtareas del sprint y asignamos un miembro a cada tarea. Esta planificación se realizó primero en Project Libre y después se trasladó a Jira. El traslado lo realizó el Scrum Master porque es el encargado del primer sprint.

Durante el sprint planning, se decidió eliminar las siguientes historias de usuario:
   - HU 6. Carga rápida del catálogo y del contenido
   - HU 7. Baja latencia en la reproducción de videos
   - HU 8. Disponibilidad 24/7

El motivo por el que se eliminaron, fue que estas historias de usuario realizan tareas que solo se llevan a cabo una vez se despliega la aplicación, por lo que no se pueden hacer en el primer sprint. 

## Sprint Review
En esta reunión se concluyó que algunas subtareas no habían podido ser implementadas debido a falta de tiempo y a problemas con el repositorio. La tarea que no se pudo implementar fue la **HU 5. Gestión del contenido por parte del Gestor**. Es por eso que decidimos trasladar esta tarea al segundo sprint.
El resto de tareas se habían implementado de manera correcta así que se podrá trabajar sobre ellas en las siguientes iteraciones.

## Sprint Retrospective
A continuación, se realizó el **sprint retrospective**, que principalmente se centró en cambiar la forma en la que habíamos estado trabajando con Github para acercarse más a lo que nos indicó el profesor de la asignatura en las prácticas. En resumen: los repositorios se limpiaron y se volvieron a hacer los commits y merges necesarios para devolver a las ramas a su estado correcto. Además, se creó una plantilla para subir los mensajes de commits y nos pusimos de acuerdo en cómo se iban a hacer los commits a partir de esta reunión.
Es por este motivo que algunos commits aparecen después del sprint, pues se habían completado antes pero aún no se habían podido subir al repositorio.

## Informes

![imagen](https://github.com/user-attachments/assets/42aed54b-8a2c-404f-bc8a-676e68b44e7e)

![imagen](https://github.com/user-attachments/assets/9c00da8a-79f0-4f7d-a82c-9572855ae6d9)


# 2️⃣ Segundo Sprint

## Sprint Planning
El siguiente paso sería la organización del segundo sprint. Por tanto, definimos las subtareas del sprint y asignamos un miembro a cada tarea. Esta planificación se realizó primero en Project Libre y después se trasladó a Jira. El traslado lo realizó el Scrum Master porque era quien tenía más experiencia en tratar con Jira y Project Libre, además de tener tiempo libre para hacer dicho traslado.

Durante el sprint planning, se decidió eliminar las siguientes historias de usuario:
   - **HU 9. Funciones de pausa, avance rápido y retroceso**, porque habíamos cambiado la forma de insertar los vídeos y por tanto ya no era aplicable.
   - **HU 11. OAuth**, porque consideramos que era mejor centrarse en otros aspectos.
   - **HU 14. Búsqueda avanzada**, se **sustituyó por HU 19. Categorías y generos de contenido** porque decidimos que la búsqueda avanzada podríamos hacerla mejor al tener las etiquetas ya creadas, por lo que se dejó para el siguiente sprint.

Una vez eliminadas, cada miembro del equipo comenzó a trabajar por separado en sus subtareas.

## Sprint Review

Durante el sprint review, se llevó a cabo un análisis exhaustivo de las tareas no completadas en el segundo sprint. Las tareas específicas que no se lograron finalizar incluyeron:

   - **HU 13. Recuperación de contraseñas**: esta historia de usuario era más complicada y larga de lo que parecia y no se pudo completar en este sprint.

## Informes

![imagen](https://github.com/user-attachments/assets/1052dc4d-5227-41f6-b8ac-3f960ffb41b8)

![imagen](https://github.com/user-attachments/assets/a1be045a-e13f-425b-9a65-007c6f78830b)


# 3️⃣ Tercer Sprint

## Sprint Planning

El siguiente paso sería la organización del tercer sprint. Por tanto, definimos las subtareas del sprint y asignamos un miembro a cada tarea. Esta planificación se realizó primero en Project Libre y después se trasladó a Jira. El traslado lo realizó el Scrum Master porque era quien tenía más experiencia en tratar con Jira y Project Libre, además de tener tiempo libre para hacer dicho traslado.

Durante el sprint planning, se revisaron y ajustaron las historias de usuario del backlog para el tercer sprint:

### 1. **Historias de Usuario Eliminadas**:
   - **HU 15. Funciones de volumen (subir, bajar, silenciar)**: no se incluye dado que no es necesario según la tecnología que se usa para reproducir el contenido.
   - **HU 17. Capacidad para gestionar picos de tráfico**: el equipo decidió priorizar otras funcionalidades críticas sobre esta historia de usuario.
   - **HU 19. Categorías y generos de contenido**: las categorías, como se explicó anteriormente, ya se realizaron en el sprint anterior.

### 2. **Historias de Usuario a Reincluir**:
   - **HU 13. Recuperación de contraseñas**: Esta funcionalidad no fue completada en el segundo sprint y se reincorpora al tercer sprint para asegurar su finalización.

### 3. **Nuevas Historias de Usuario Añadidas**:
   - **HU 30. Integrar backend y frontend (Sprint 4)**: Con vistas al siguiente sprint, se planificó la integración de ambos lados del sistema. Se prepararán las bases de esta tarea para el sprint 4, asegurando una conectividad fluida entre backend y frontend.
   - **HU 31. Terminar páginas de gestión del frontend (Sprint 3)**: La finalización de las páginas de gestión en el frontend se añadió como una prioridad para el tercer sprint, para mejorar la funcionalidad de la interfaz y asegurar que todas las páginas necesarias de la aplicación ya estén definidas.

Con esta planificación, el equipo inició el trabajo en el tercer sprint.

## Sprint Review
Durante el sprint review, se llevó a cabo un análisis exhaustivo de las tareas no completadas en el tercer sprint.
   - **HU 31. Terminar páginas de gestión del frontend**: durante la realización de esta historia de usuario, nos percatamos de que se necesitarían más páginas frontend de las que habíamos planificado para el siguiente sprint, por lo que no se podría terminar en este sprint.

## Sprint Retrospective
Durante este sprint nos dimos de cuenta de varios fallos que se habían cometido en sprints anteriores, por lo que fue necesario crear una nueva rama en cada repositorio de GitHub, llamada **BugFix**, en donde se realizarían las distintas correcciones de errores.

## Informes

![image](https://github.com/user-attachments/assets/c7b2bd2c-4461-4f60-abf4-ebb1ce774b22)

![image-1](https://github.com/user-attachments/assets/996c9981-a607-4b63-bb4c-f42eaadb5404)

# 4️⃣ Cuarto Sprint

## Sprint Planning

En el sprint planning para el cuarto sprint, el equipo revisó y ajustó el sprint backlog, eliminando y añadiendo tareas para optimizar el avance hacia los objetivos del proyecto. La planificación se realizó con el fin de mejorar la eficiencia y asegurar que las funcionalidades se alineen con los recursos y capacidades actuales del equipo.
El día 19/11/2024 recibimos la noticia de que la fecha de entrega se había retrasado al domingo 24, lo cual nos dio algo más de tiempo para lograr entregar el proyecto a tiempo.
El día 20/11/2024 leímos la respuesta del profesor que nos indicaba que las horas registradas en Jira no estaban bien configuradas, así que lo corregimos en este dia.

### 1. **Historias de Usuario Eliminadas**:

Se tomaron varias decisiones estratégicas para reducir la carga de tareas eliminando historias de usuario que ya estaban cubiertas en iteraciones previas o que resultaron innecesarias o demasiado complejas para esta etapa:

   - **HU 21. Listado de películas y series (y documentales (con tags))**: Eliminada del sprint backlog, ya que se considera que no aporta valor adicional al proyecto en esta fase.
   - **HU 22. Descripciones detalladas del contenido**: Eliminada porque su funcionalidad ya fue cubierta en iteraciones anteriores.
   - **HU 23. Función de reproducción automática del siguiente episodio, HU 24. Subtítulos, HU 25. Reanudar videos por donde se dejó, HU 26. Compartir contenido en redes sociales**: Estas historias fueron eliminadas debido a que sus funcionalidades ya están cubiertas a través de la integración de la API de YouTube, que satisface los requisitos planteados.
   - **HU 27. Autenticación usando redes sociales**: Se decidió eliminar esta historia de usuario porque implementarla requeriría el uso de las API de cada red social, lo cual añadiría una complejidad innecesaria al proyecto.
   - **HU 28. Gestión de derechos de autor y distribución de contenido por región**: Eliminada debido a que complica en exceso la arquitectura del sistema, desviando el enfoque del proyecto de su objetivo central.

### 2. **Historias de Usuario a Reincluir**:

Algunas tareas planificadas previamente no fueron finalizadas en el tercer sprint y se consideró prioritario reincorporarlas en este sprint. Además, también se reincorporaron algunas historias de usuario desde el backlog:

   - **HU 31 Terminar páginas de gestión del frontend**: esta historia de usuario se añadió al cuarto sprint porque no dio tiempo a terminarla en el tercer sprint. Además, eran necesarias más páginas de frontend no añadidas en el tercer sprint.
   - **HU 14. Búsqueda avanzada**: una vez implementadas las categorías plenamente, se podrá implementar una búsqueda avanzada de los contenidos.
   - **HU 30. Integrar backend y frontend**: esta historia de usuario ya estaba planificada para el cuarto sprint, ya que sería en este sprint cuando se integraría backend y frontend de todos los componentes. 

## Decisiones Tomadas

1. **Optimización del Sprint Backlog**: Se eliminaron varias historias de usuario (HU-21, HU-22, HU-23, HU-24, HU-25, HU-26, HU-27, y HU-28) para reducir la carga de tareas y mantener el enfoque en los objetivos esenciales del proyecto.
2. **Incorporación de HU 31**: Reintegrar esta historia de usuario para asegurar la finalización de las páginas de gestión en el frontend, aspecto clave para la presentación del proyecto y la experiencia de usuario.
3. Implementar las Github Actions.

Con esta planificación, el equipo avanzará en el cuarto sprint centrado en consolidar las funcionalidades críticas y mejorar la estructura de la aplicación, optimizando los esfuerzos para garantizar una entrega alineada con los objetivos establecidos.

## Sprint Review
Una vez revisado todo el proyecto, y que todos los componentes eran plenamente funcionales, se entregó el proyecto en la correspondiente tarea del campus virtual.

## Sprint Retrospective
Durante este sprint nos dimos de cuenta de varios fallos que se habían cometido en sprints anteriores, por lo que fue necesario realizar muchas correcciones de errores en las ramas **BugFix** de los repositorios.

## Informes

![image](https://github.com/user-attachments/assets/54d562a0-e0f2-44d7-beaa-a898077e4226)

![image-1](https://github.com/user-attachments/assets/741ad626-66d5-476a-bf07-eae7567e4b1b)

# Informes generales

## Diagrama de flujo acumulado
![imagen](https://github.com/user-attachments/assets/9bb5e3dc-7d23-486b-9e7a-44a9f3030998)

