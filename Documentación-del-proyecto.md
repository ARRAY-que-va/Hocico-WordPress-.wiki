Documentación del proyecto: Portal de animales domésticos
La documentación fundamental para el desarrollo y administración del proyecto "Portal de Mascotas" se encuentra en esta sección de la Wiki de GitHub. El plan de menú, la estructura del sitio web y las responsabilidades que corresponden a cada integrante del equipo se describen aquí.

# 1. Estructura del Sitio Web

## 1. Composición del sitio web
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