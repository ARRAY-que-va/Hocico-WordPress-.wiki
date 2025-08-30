Documentación del proyecto: Portal de animales domésticos
La documentación fundamental para el desarrollo y administración del proyecto "Portal de Mascotas" se encuentra en esta sección de la Wiki de GitHub. El plan de menú, la estructura del sitio web y las responsabilidades que corresponden a cada integrante del equipo se describen aquí.

# 1. Estructura del Sitio Web


La estructura del sitio web está concebida para ser intuitiva y brindar una experiencia de usuario sin interrupciones, estableciendo conexiones eficaces entre los usuarios y las mascotas o los establecimientos.

### Página de Inicio (/):

Carrusel o sección destacada de mascotas en adopción/venta.

Barra de búsqueda principal (mascotas, establecimientos).

Enlaces rápidos a categorías populares (perros, gatos, etc.).

Sección de establecimientos destacados o cercanos.

CTA para "Registrar mi establecimiento" o "Publicar mascota".

### Buscador de Mascotas (/mascotas):

Filtros avanzados (especie, raza, edad, ubicación, estado - adopción/venta).

Resultados de búsqueda con tarjetas de mascotas.

Paginación.

### Detalle de Mascota (/mascotas/:id):

Fotos de alta resolución de la mascota.

Descripción detallada.

Información del establecimiento que la ofrece.

Botón de contacto/interés.

Productos relacionados del establecimiento.

Buscador de Establecimientos (/establecimientos):

Filtros (tipo de establecimiento: tienda, refugio, criador; ubicación, servicios).

Resultados de búsqueda con tarjetas de establecimientos.

Paginación.

### Perfil de Establecimiento (/establecimientos/:id):

Información detallada del establecimiento (dirección, contacto, horario).

Listado de mascotas disponibles.

Tienda de Productos del Establecimiento (/establecimientos/:id/tienda):

Catálogo de productos del establecimiento.

Categorías y filtros de productos.

Funcionalidad de añadir al carrito.

### Detalle de Producto (/establecimientos/:id/tienda/:producto_id):

Descripción del producto, fotos, precio.

Información de envío/recogida.

Botón de "Añadir al carrito".

### Carrito de Compras (/carrito):

Listado de productos seleccionados.

Resumen del pedido.

Proceso de checkout.

### Perfil de Usuario (/perfil):

Información personal del usuario.

Historial de interacciones (mascotas consultadas, compras realizadas).

Configuración de la cuenta.

### Registro/Login (/registro, /login):

Formularios para la creación de cuentas y acceso.

### Sobre Nosotros (/sobre-nosotros):

Misión y visión del proyecto.

Información del equipo.

### Contacto (/contacto):

Formulario de contacto.

Información de soporte.

# 2. Plan de menú

El menú de navegación principal estará ubicado en la cabecera del sitio y será coherente en todas las páginas para facilitar el acceso a las secciones clave.

## Menú Principal (Cabecera):

Inicio: Navega a la página principal.

Mascotas: Acceso directo al buscador de mascotas.

Establecimientos: Acceso directo al buscador de establecimientos.

Productos: Podría ser un enlace genérico a un buscador de productos global o un submenú que agrupe "Tiendas por Establecimiento".

Iniciar Sesión / Registrarse (visible si el usuario no ha iniciado sesión).

Mi Perfil (visible si el usuario ha iniciado sesión).

Carrito (ícono o enlace visible en todo momento).

## Menú Secundario (Footer):

Enlaces a "Sobre Nosotros", "Contacto", "Términos y Condiciones", "Política de Privacidad".

## Menú Contextual (Dentro de Perfil de Establecimiento):

Pestañas o enlaces internos para navegar entre "Mascotas Disponibles" y "Tienda de Productos" del establecimiento específico.

# 3. Responsabilidades de cada Miembro del Equipo

De momento estaremos realizando una división de tareas indistintivamente, durante el transcurso del proyecto haremos una detección de fortalezas y debilidades para declarar los roles de cada integrante.