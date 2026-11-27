# Software Aplicativo — Semana 7: Panel Administrativo de Joomla

## Introducción al Panel Administrativo (Administrator / Back-end)

El **panel administrativo** de Joomla (accesible habitualmente desde `/administrator` en la URL del sitio) es el entorno central de gestión donde los administradores, editores y gestores configuran el sitio web, administran contenidos, controlan permisos de usuarios y mantienen la plataforma actualizada y segura.

En las versiones modernas de Joomla (Joomla 4 y 5), el back-end cuenta con una interfaz organizada mediante un **menú lateral izquierdo**, un **panel de control (Dashboard)** con módulos informativos y una **barra superior** con accesos rápidos (como ver el sitio público, revisar notificaciones o cerrar sesión).

---

## Secciones Principales del Panel Administrativo y Para Qué Sirve Cada Una

### 1. Panel de Control (Home Dashboard)
Es la vista principal al iniciar sesión. Muestra un resumen visual del estado del sitio mediante tarjetas o módulos:
* **Acciones rápidas:** Accesos directos para crear artículos, gestionar menús, subir archivos o revisar actualizaciones.
* **Estado del sistema y notificaciones:** Avisos sobre actualizaciones pendientes del núcleo o extensiones, seguridad y configuración.
* **Actividad reciente:** Registro de contenidos creados o modificados recientemente.

![Home Dashboard de Joomla](dashboard.png)

### 2. Contenido (Content)
Se encarga de todo lo que el usuario lee o ve en las páginas del sitio:
* **Artículos (Articles):** Creación, edición, publicación, programación y organización de textos, noticias o páginas informativas. Soporta estados como *Publicado*, *Despublicado*, *Archivado* o *En la papelera*.
* **Categorías (Categories):** Permite agrupar artículos de forma jerárquica (por ejemplo, categorías y subcategorías) para facilitar la navegación y el orden del sitio.
* **Campos y Grupos de Campos (Fields / Field Groups):** Permite añadir campos personalizados a los artículos (como precios, fechas, enlaces o textos extra) sin tener que modificar código.
* **Multimedia (Media):** Gestor de archivos para subir, organizar en carpetas, renombrar o eliminar imágenes, documentos (como PDF) y otros recursos multimedia.
* **Sitio Destacado (Featured Articles):** Define qué artículos aparecen destacados en secciones especiales o en la portada.

![Gestión de Artículos en Joomla](articles.png)

### 3. Menús (Menus)
Controla la navegación del sitio web y la estructura de enlaces:
* **Gestionar Menús:** Permite crear o administrar menús (por ejemplo, *Main Menu*, menú superior o menú de pie de página).
* **Elementos de Menú (Menu Items):** Define cada enlace de navegación y a qué apunta (un artículo específico, una categoría tipo blog, un componente, una URL externa, etc.), además de controlar su orden y visibilidad.

### 4. Componentes (Components)
Los componentes son las extensiones más grandes y complejas de Joomla; suelen gestionar funcionalidades completas o secciones propias del sitio. Entre los más comunes están:
* **Banners:** Gestión de anuncios o banners publicitarios y clientes asociados.
* **Contactos (Contacts):** Creación de perfiles de contacto y formularios de contacto.
* **Mensajes (Messages):** Sistema interno de mensajería entre usuarios administradores.
* **Etiquetas (Tags):** Administración de etiquetas transversales para clasificar contenidos más allá de las categorías.
* **Búsqueda Inteligente (Smart Search / Finder):** Indexación y configuración del buscador avanzado del sitio.
* **Redirecciones (Redirections):** Gestión de redirecciones (por ejemplo, URLs antiguas que cambian a nuevas direcciones para evitar errores 404).
* *Nota:* Si instalas extensiones de terceros (como tiendas, formularios avanzados o gestores específicos), suelen aparecer aquí.

### 5. Usuarios (Users)
Joomla cuenta con un sistema granular de **Control de Acceso (ACL — Access Control List)** para definir quién puede hacer qué:
* **Gestionar (Manage):** Crear, editar, activar/bloquear o eliminar cuentas de usuarios y asignarles grupos.
* **Grupos (Groups):** Define roles o grupos de usuarios (como *Public*, *Registered*, *Author*, *Editor*, *Publisher*, *Manager*, *Administrator* o *Super Users*).
* **Niveles de Acceso (Access Levels / Viewing Access Levels):** Determina qué grupos pueden **ver** determinados contenidos, módulos o ítems de menú.
* **Notas de Usuario y Mensajería Privada:** Herramientas de seguimiento interno y comunicación administrativa.
* **Campos de Usuario:** Permite agregar datos adicionales al perfil de los usuarios.

### 6. Sistema (System)
Es el panel técnico, de configuración global y de mantenimiento de la plataforma:
* **Configuración Global (Global Configuration):** Ajustes generales del sitio: nombre del sitio, modo *Sitio fuera de línea* (mantenimiento), metadatos y SEO, configuración de base de datos, servidor, caché, permisos globales y envío de correos.
* **Instalar (Install):** Permite instalar extensiones (componentes, módulos, plugins, idiomas o plantillas) subiendo un paquete `.zip`, desde una carpeta o desde el directorio web de Joomla.
* **Gestionar (Manage):** Administración de extensiones instaladas (habilitar, deshabilitar o desinstalar), idiomas, actualización de bases de datos y revisión de elementos.
* **Plantillas (Templates):** Controla el diseño visual tanto del sitio público (*Site Templates*) como del panel administrativo (*Administrator Templates*), permitiendo asignar estilos y editar archivos de plantilla.
* **Actualizar (Update):** Revisa e instala actualizaciones de **Joomla** y de las **extensiones**, algo clave para la seguridad y estabilidad.
* **Mantenimiento / Información del Sistema:** Limpieza de caché, revisión de caché expirada, gestión de sesiones/bloqueos, tareas programadas (*Scheduled Tasks*) y consulta de información del entorno del servidor.

### 7. Ayuda (Help)
Ofrece accesos rápidos a documentación oficial, información de la versión de Joomla instalada, soporte y recursos de la comunidad.

---

## Buenas Prácticas de Administración

* **Mantener todo actualizado:** Aplicar actualizaciones del núcleo de Joomla y de extensiones de forma periódica.
* **Principio de menor privilegio:** Asignar a cada usuario solo el grupo y nivel de acceso estrictamente necesario.
* **Respaldos previos:** Hacer copias de seguridad (archivos y base de datos) antes de actualizar Joomla, instalar nuevas extensiones o realizar cambios mayores.
* **Uso de modo mantenimiento:** Activar *Sitio fuera de línea* cuando se realicen cambios importantes en producción.