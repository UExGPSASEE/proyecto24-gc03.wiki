# 📝 Requisitos Funcionales e Historias de Usuario

## 1. Tipos de Usuarios
- **1a. Usuario Cliente**: son los clientes de la plataforma que pagan suscripciones y visualizan el contenido.
    - *Como cliente, quiero poder registrarme en la plataforma para poder usarla.*

- **1b. Usuario Gestor de contenido**: son los trabajadores que suben contenido a la aplicación y lo mantienen actualizado.
    - *Como gestor, quiero poder subir contenido audivisual al sistema.*

- **1c. Usuario Administrador**: es el responsable de los gestores de contenido.
    - *Como administrador, quiero poder gestionar a los gestores de contenido de la plataforma.*

## 2. Gestión de Usuarios
- **2a. Registro y autenticación de usuarios (correo electrónico)**.
    - *Como usuario, quiero poder registrarme en el sistema.*

- **2b. Recuperación de contraseñas**.
    - *Como usuario, quiero poder recuperar mi contraseña.*

## 3. Catálogo de Contenidos
- **3a. Gestión de contenido por parte del gestor (CRUD)**.
    - *Como gestor, quiero poder realizar operaciones CRUD sobre el contenido para gestionarlo correctamente.*

- **3b. Listado de películas y series (y documentales (con tags))**.
    - *Como cliente, quiero poder elegir entre películas y series para tener más variedad.*

- **3c. Categorías y géneros de contenido**.
    - *Como cliente, quiero que el contenido esté etiquetado para conocerlo mejor.*

- **3d. Búsqueda avanzada por título, género, etc.**
    - *Como cliente, quiero poder realizar búsquedas avanzadas por distintos parámetros.*

- **3e. Descripciones detalladas del contenido (sinopsis, reparto, tráiler, etc.)**.
    - *Como cliente, quiero poder leer descripciones detalladas del contenido para saber mejor qué contenido ver.*

## 4. Reproducción de Contenidos
- **4a. Función de reproducción automática del siguiente episodio en series (Opcional)**.
    - *Como cliente, quiero que tras terminar de visualizar un episodio, avance al siguiente (si lo hay).*

- **4b. Funciones de pausa, avance rápido y retroceso**.
    - *Como cliente, quiero poder interactuar con el contenido visualizado.*

- **4c. Funciones de volumen (subir, bajar, silenciar)**.
    - *Como cliente, quiero poder controlar el volumen del contenido.*

- **4d. Subtítulos**.
    - *Como cliente, quiero poder tener subtítulos en el contenido.*

## 5. Lista de favoritos y otras funcionalidades
- **5a. Funcionalidad de "Mi Lista" para agregar contenidos favoritos**.
    - *Como usuario cliente, quiero poder agregar a “Mi lista“ mis contenidos favoritos para poder almacenar en un mismo sitio todo lo que quiero ver en un futuro.*

- **5b. Seguimiento de las visualizaciones (poder reanudar el video por donde lo dejaste)**.
    - *Como usuario cliente, quiero que si dejo de ver a la mitad una película o un capítulo, la siguiente vez que lo reproduzca este siga en el minuto que lo dejé.*

- **5c. Botón de “me gusta”**.
    - *Como usuario cliente, quiero poder saber cuántas personas de la plataforma han indicado que “les gusta” un determinado contenido, así como indicarlo yo.*

## 6. Integración con Redes Sociales (Usando APIs)
- **6a. Opción de compartir contenido o recomendaciones a través de redes sociales**.
    - *Como usuario, quiero poder compartir el contenido que veo a través de redes sociales para comunicarme con la gente.*

- **6b. Autenticación usando cuentas de redes sociales (Google, etc.)**.
    - *Como usuario, quiero poder autenticarme usando mi cuenta de Google por comodidad.*

# 🌐 Requisitos No Funcionales e Historias de Usuario

## 1. Rendimiento
- **1a. Carga rápida del catálogo y del contenido**.
    - *Como usuario cliente, quiero poder ver el contenido rápidamente.*
    
- **1b. Baja latencia en la reproducción de videos**.
    - *Como usuario cliente, quiero poder ver los videos rápidamente.*

- **1c. Capacidad para gestionar picos de tráfico sin afectar la calidad del servicio**.
    - *Como usuario gestor, quiero ser capaz de gestionar los picos de tráfico para que no afecten a la calidad del servicio.*

## 2. Disponibilidad
- **2a. Disponibilidad 24/7**.
    - *Como cliente, quiero que el contenido esté siempre disponible.*

## 3. Seguridad
- **3a. Cifrado de datos durante el almacenamiento y la transmisión (HTTPS)**.
    - *Como usuario, quiero que mis datos se cifren para que estén seguros.*

- **3b. Gestión segura de la autenticación y los datos personales de los usuarios. (OAuth)**.
    - *Como usuario, quiero que mis datos se almacenen de forma segura.*

## 4. Experiencia de Usuario (UX)
- **4a. Interfaz de usuario intuitiva y fácil de usar**.
    - *Como usuario, quiero usar una interfaz intuitiva para no perderme.*

- **4b. Navegación fluida y bien organizada del catálogo**.
    - *Como usuario, quiero poder navegar cómodamente por el contenido.*

- **4c. Adaptabilidad a diferentes tamaños de pantalla y dispositivos**.
    - *Como usuario, quiero poder usar la aplicación en distintos dispositivos.*

## 5. Escalabilidad (horizontal)
- **5a. Infraestructura escalable para soportar crecimiento de usuarios, contenido y funcionalidades**.
    - *Como administrador, quiero que la infraestructura sea escalable para poder aumentar su tamaño fácilmente.*

## 6. Legal y Cumplimiento
- **6a. Cumplimiento con regulaciones de privacidad de datos (ej. GDPR en Europa)**.
    - *Como usuario, quiero que la aplicación cumpla con regulaciones de privacidad para que mis datos estén seguros.*

- **6b. Gestión de derechos de autor y distribución de contenido por región**.
    - *Como usuario, quiero tener seguridad de que no se están vulnerando derechos de autor en la plataforma para tener confianza.*

- **6c. Políticas de privacidad claras para los usuarios**.
    - *Como usuario, quiero poder tener acceso fácil a mi política de privacidad para conocer mis derechos.*

# 🔗 Relaciones entre Requisitos
- Usuarios: CRUD de usuario (crear, leer, modificar y borrar).
- Tipos de Usuarios ↔ Gestión de usuarios.
- Catálogo de contenido: CRUD y listar.
- Gestor de contenido ↔ CRUD de catálogo (crear, leer, modificar y borrar).
- Etiquetas ↔ Catálogo.
- Búsqueda ↔ Catálogo.
- Reproducción de contenido ↔ Catálogo.
- Reanudar visualización ↔ Catálogo y Usuarios.
- Lista de favoritos ↔ Catálogo y Usuarios.
- Botón de me gusta ↔ Catálogo y Usuarios.
- Infraestructura de video ↔ Catalogo.

# 🕒 Prioridad y Estimación de los Requisitos
| **Requisito**                                                                                         | **Prioridad** | **Tipo Requisito** | **Horas** |
|-------------------------------------------------------------------------------------------------------|---------------|--------------------|-----------|
| Definición de Usuario Cliente                                                                          | Alta          | Funcional           | 1.5       |
| Definición de Usuario Gestor                                                                           | Alta          | Funcional           | 1.5       |
| Definición de Usuario Administrador                                                                    | Alta          | Funcional           | 1.5       |
| Registro y autenticación de usuarios (correo electrónico)                                              | Alta          | Funcional           | 5         |
| Funciones de pausa, avance rápido y retroceso                                                          | Alta          | Funcional           | 1.5       |
| Gestión de contenido por parte del gestor (CRUD)                                                       | Alta          | Funcional           | 6.5       |
| Carga rápida del catálogo y del contenido                                                              | Alta          | No Funcional        | 0.5       |
| Baja latencia en la reproducción de videos                                                             | Alta          | No Funcional        | 1         |
| Disponibilidad 24/7.                                                                                   | Alta          | No Funcional        | 1         |
| Cifrado de datos durante el almacenamiento y la transmisión (HTTPS)                                    | Alta          | No Funcional        | 1         |
| Gestión segura de la autenticación y los datos personales de los usuarios. (OAuth)                     | Alta          | No Funcional        | 3         |
| Interfaz de usuario intuitiva y fácil de usar                                                          | Alta          | No Funcional        | 4         |
| Recuperación de contraseñas                                                                            | Media         | Funcional           | 3.5       |
| Búsqueda avanzada por título, género, etc.                                                             | Media         | Funcional           | 5         |
| Funciones de volumen (subir, bajar, silenciar)                                                         | Media         | Funcional           | 2.5       |
| Botón "Like"                                                                                           | Media         | Funcional           | 4.5       |
| Capacidad para gestionar picos de tráfico sin afectar la calidad del servicio                          | Media         | No Funcional        | 0.5       |
| Listado de películas y series (y documentales con tags)                                                | Baja          | Funcional           | 3         |
| Categorías y géneros de contenido                                                                      | Baja          | Funcional           | 2         |
| Descripciones detalladas del contenido (sinopsis, reparto, tráiler, etc.)                              | Baja          | Funcional           | 1         |
| Función de reproducción automática del siguiente episodio en series                                    | Baja          | Funcional           | 2         |
| Subtítulos                                                                                             | Baja          | Funcional           | 3         |
| Funcionalidad "Mi Lista" (lista de favoritos)                                                          | Baja          | Funcional           | 6         |
| Reanudar videos por donde se dejó                                                                      | Baja          | Funcional           | 5         |
| Compartir contenido en redes sociales                                                                  | Baja          | Funcional           | 2         |
| Autenticación usando redes sociales (Google, etc.)                                                     | Baja          | No Funcional        | 2         |
| Adaptabilidad a diferentes tamaños de pantalla y dispositivos                                          | Baja          | No Funcional        | 3         |
| Gestión de derechos de autor y distribución de contenido por región.                                   | Baja          | No Funcional        | 0.5       |
| Políticas de privacidad claras para los usuarios                                                       | Baja          | No Funcional        | 0.5       |

# 🏃‍♂️ Planificación de los Sprint

| **Nº de sprint** | **Tiempo estimado** | **Requisitos**                                                                                                                                             |
|------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1                | 18.5                | - Definición de Usuario Cliente <br> - Definición de Usuario Gestor <br> - Definición de Usuario Administrador <br> - Registro y autenticación de usuarios (correo electrónico) <br> - Gestión de contenido por parte del gestor (CRUD) <br> - Carga rápida del catálogo y del contenido <br> - Baja latencia en la reproducción de videos <br> - Disponibilidad 24/7 |
| 2                | 18                  | - Funciones de pausa, avance rápido y retroceso <br> - Cifrado de datos durante el almacenamiento y la transmisión (HTTPS) <br> - Gestión segura de la autenticación y los datos personales de los usuarios (OAuth) <br> - Interfaz de usuario intuitiva y fácil de usar <br> - Recuperación de contraseñas <br> - Búsqueda avanzada por título, género, etc. |
| 3                | 18.5                | - Funciones de volumen (subir, bajar, silenciar) <br> - Botón "Like" <br> - Capacidad para gestionar picos de tráfico sin afectar la calidad del servicio <br> - Funcionalidad "Mi Lista" (lista de favoritos) <br> - Categorías y géneros de contenido <br> - Adaptabilidad a diferentes tamaños de pantalla y dispositivos |
| 4                | 19                  | - Listado de películas y series (y documentales con tags) <br> - Descripciones detalladas del contenido (sinopsis, reparto, tráiler, etc.) <br> - Función de reproducción automática del siguiente episodio en series <br> - Subtítulos <br> - Reanudar videos por donde se dejó <br> - Compartir contenido en redes sociales <br> - Autenticación usando redes sociales (Google, etc.) <br> - Gestión de derechos de autor y distribución de contenido por región <br> - Políticas de privacidad claras para los usuarios |             

# 💵 Viabilidad del Proyecto 

**Número de sprints:** 4

**Duración de sprints:** 1 semana

**Número de horas máximas de Sprint:** 21h

**Requisitos x sprint:**

- Sprint 1: 8
- Sprint 2: 6
- Sprint 3: 6
- Sprint 4: 9

## Gráficos de viabilidad

### Product Owner  
![image](https://github.com/user-attachments/assets/c31a5148-eded-4651-972d-f6e21ce8d2ad)

### Scrum master
![image](https://github.com/user-attachments/assets/f49eff5d-5483-4e0b-9ee3-a4e47e64b060)

### Programador Senior
![image](https://github.com/user-attachments/assets/6aa46ec7-d874-4810-af3e-942018b8f329)

### Programador Junior   
![image](https://github.com/user-attachments/assets/d187013c-d054-4d5a-bacb-5e6a6d19b71e)

### General
![image](https://github.com/user-attachments/assets/bbd5e093-264c-422c-bf06-b0c0733adcd0)

       