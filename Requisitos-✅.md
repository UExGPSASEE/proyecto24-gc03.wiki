# 📝 Requisitos Funcionales

1. Gestión de Usuarios
    1. Registro y autenticación de usuarios (correo electrónico).
    2. Recuperación de contraseñas.
2. Catálogo de Contenidos
    1. Listado de películas, series y documentales.
    2. Categorías y géneros de contenido.
    3. Búsqueda avanzada por título, actor, género, etc.
    4. Descripciones detalladas del contenido (sinopsis, reparto, tráiler, etc.).
3. Reproducción de Contenidos
    1. Opción de seleccionar subtítulos y audio en varios idiomas.
    2. Función de reproducción automática del siguiente episodio en series.
    3. Funciones de pausa, avance rápido y retroceso.
4. Listas Personalizadas y Favoritos
    1. Funcionalidad de "Mi Lista" para agregar contenidos favoritos.
    2. Historial de visualización.
    3. Calificación del contenido (estrellas o pulgares arriba/abajo).
5. Infraestructura de Video
    1. Sistema de compresión y codificación de video (H.264, H.265, VP9, AV1).
    2. Red de distribución de contenidos (CDN) para asegurar una transmisión rápida y estable.
6. Integración con Redes Sociales
    1. Opción de compartir contenido o recomendaciones a través de redes sociales.
    2. Autenticación usando cuentas de redes sociales (Facebook, Google, etc.).

# 🌐 Requisitos No Funcionales

1. Rendimiento
    1. Carga rápida del catálogo y del contenido.
    2. Baja latencia en la reproducción de videos.
    3. Capacidad para gestionar picos de tráfico sin afectar la calidad del servicio.
2. Disponibilidad
    1. Disponibilidad 24/7.
3. Seguridad
    1. Cifrado de datos durante el almacenamiento y la transmisión (HTTPS, DRM).
    2. Gestión segura de la autenticación y los datos personales de los usuarios.
4. Experiencia de Usuario (UX)
    1. Interfaz de usuario intuitiva y fácil de usar.
    2. Navegación fluida y bien organizada del catálogo.
    3. Adaptabilidad a diferentes tamaños de pantalla y dispositivos.
5. Escalabilidad
    1. Infraestructura escalable para soportar crecimiento de usuarios, contenido y funcionalidades.
6. Legal y Cumplimiento
    1. Cumplimiento con regulaciones de privacidad de datos (ej. GDPR en Europa).
    2. Gestión de derechos de autor y distribución de contenido por región.
    3. Políticas de privacidad claras para los usuarios.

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

# 🕒 Estimación de los Requisitos
| **Requisito**                                                                      | **Prioridad** | **Tipo Requisito**  |
|------------------------------------------------------------------------------------|---------------|---------------------|
| Definición de Usuario Cliente                                                      | Alta          | Funcional           |
| Definición de Usuario Gestor                                                       | Alta          | Funcional           |
| Definición de Usuario Administrador                                                | Alta          | Funcional           |
| Registro y autenticación de usuarios (correo electrónico)                          | Alta          | Funcional           |
| Gestión de contenido por parte del gestor (CRUD)                                   | Alta          | Funcional           |
| Funciones de pausa, avance rápido y retroceso                                      | Alta          | Funcional           |
| Carga rápida del catálogo y del contenido                                          | Alta          | No Funcional        |
| Baja latencia en la reproducción de videos                                         | Alta          | No Funcional        |
| Disponibilidad 24/7.                                                               | Alta          | No Funcional        |
| Cifrado de datos durante el almacenamiento y la transmisión (HTTPS).               | Alta          | No Funcional        |
| Gestión segura de la autenticación y los datos personales de los usuarios. (OAuth) | Alta          | No Funcional        |
| Interfaz de usuario intuitiva y fácil de usar                                      | Alta          | No Funcional        |
| Recuperación de contraseñas                                                        | Media         | Funcional           |
| Búsqueda avanzada por título, género, etc.                                         | Media         | Funcional           |
| Funciones de volumen (subir, bajar, silenciar)                                     | Media         | Funcional           |
| Botón "Like"                                                                       | Media         | Funcional           |
| Capacidad para gestionar picos de tráfico sin afectar la calidad del servicio      | Media         | No Funcional        |
| Listado de películas y series (y documentales con tags)                            | Baja          | Funcional           |
| Categorías y géneros de contenido                                                  | Baja          | Funcional           |
| Descripciones detalladas del contenido (sinopsis, reparto, tráiler, etc.)          | Baja          | Funcional           |
| Función de reproducción automática del siguiente episodio en series                | Baja          | Funcional           |
| Subtítulos                                                                         | Baja          | Funcional           |
| Funcionalidad "Mi Lista" (lista de favoritos)                                      | Baja          | Funcional           |
| Reanudar videos por donde se dejó                                                  | Baja          | Funcional           |
| Compartir contenido en redes sociales                                              | Baja          | Funcional           |
| Autenticación usando redes sociales (Google, etc.)                                 | Baja          | No Funcional        |
| Adaptabilidad a diferentes tamaños de pantalla y dispositivos                      | Baja          | No Funcional        |
| Gestión de derechos de autor y distribución de contenido por región.               | Baja          | No Funcional        |
| Políticas de privacidad claras para los usuarios                                   | Baja          | No Funcional        |

| **Nº de sprint** | **Tiempo estimado** | **Requisitos**                                                                                                                                                          |
|------------------|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1                | 18.5                | - Definición de Usuario Cliente                                                                                                                                         |
|                  |                     | - Definición de Usuario Gestor                                                                                                                                          |
|                  |                     | - Definición de Usuario Administrador                                                                                                                                   |
|                  |                     | - Registro y autenticación de usuarios (correo electrónico)                                                                                                             |
|                  |                     | - Gestión de contenido por parte del gestor (CRUD)                                                                                                                      |
|                  |                     | - Carga rápida del catálogo y del contenido                                                                                                                             |
|                  |                     | - Baja latencia en la reproducción de videos                                                                                                                            |
|                  |                     | - Disponibilidad 24/7.                                                                                                                                                  |
| 2                | 18                  | - Funciones de pausa, avance rápido y retroceso                                                                                                                         |
|                  |                     | - Cifrado de datos durante el almacenamiento y la transmisión (HTTPS).                                                                                                  |
|                  |                     | - Gestión segura de la autenticación y los datos personales de los usuarios. (OAuth)                                                                                    |
|                  |                     | - Interfaz de usuario intuitiva y fácil de usar                                                                                                                         |
|                  |                     | - Recuperación de contraseñas                                                                                                                                           |
|                  |                     | - Búsqueda avanzada por título, género, etc.                                                                                                                            |
| 3                | 18.5                | - Funciones de volumen (subir, bajar, silenciar)                                                                                                                        |
|                  |                     | - Botón "Like"                                                                                                                                                          |
|                  |                     | - Capacidad para gestionar picos de tráfico sin afectar la calidad del servicio                                                                                         |
|                  |                     | - Funcionalidad "Mi Lista" (lista de favoritos)                                                                                                                         |
|                  |                     | - Categorías y géneros de contenido                                                                                                                                     |
|                  |                     | - Adaptabilidad a diferentes tamaños de pantalla y dispositivos                                                                                                         |
| 4                | 19                  | - Listado de películas y series (y documentales con tags)                                                                                                               |
|                  |                     | - Descripciones detalladas del contenido (sinopsis, reparto, tráiler, etc.)                                                                                             |
|                  |                     | - Función de reproducción automática del siguiente episodio en series                                                                                                   |
|                  |                     | - Subtítulos                                                                                                                                                            |
|                  |                     | - Reanudar videos por donde se dejó                                                                                                                                     |
|                  |                     | - Compartir contenido en redes sociales                                                                                                                                 |
|                  |                     | - Autenticación usando redes sociales (Google, etc.)                                                                                                                   |
|                  |                     | - Gestión de derechos de autor y distribución de contenido por región.                                                                                                  |
|                  |                     | - Políticas de privacidad claras para los usuarios                                                                                                                     |                                                                                                                