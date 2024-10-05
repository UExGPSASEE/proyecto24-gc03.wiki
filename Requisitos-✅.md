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
| Autenticación usando redes sociales (Google, etc.)                                                     | Baja          | No Funcional        | 3         |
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