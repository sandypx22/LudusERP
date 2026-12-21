# LudusERP

Aplicación web de tienda de videojuegos con gestión interna (ERP), hecha en equipo de 3 personas (Aleix, Dídac y Sandra). Tiene varios roles: cliente, colaborador, gestor de clientes, gestor de productos, gestor de inventario y administrador.

## Mi parte

- **Departamentos:** CRUD completo (alta, listado, modificación y borrado).
- **Módulo de clientes (gestor de clientes):** listado con buscador y filtros, activar/inactivar cuentas, eliminar con confirmación, aviso de cuenta inactiva en el login y solicitud de activación por parte del cliente. Cuando el gestor activa una cuenta, se avisa al cliente por correo.
- **Cesta y pedidos:** cesta con una unidad por juego y usuario, pedido con asignación de claves de licencia y pago con Stripe.
- **Reserva de claves:** al iniciar el pago, con bloqueo pesimista para que dos clientes no reciban la misma clave.
- **Avisos de poco stock:** correo automático al gestor de inventario.
- **Notificaciones en tiempo real:** con WebSockets, para el gestor de clientes (solicitudes de activación) y el gestor de productos (juegos pendientes de revisión).
- **Demo del proyecto:** presenté las vistas de aprovisionamiento y ventas (gestor de inventario),y servidores externos. 

## Herramientas y tecnologías

- Java y Spring Boot (MVC, Spring Data JPA, Spring Security con roles)
- Thymeleaf y HTML
- Base de datos SQL con migraciones versionadas (Flyway)
- WebSockets
- Stripe (pagos)
- Mailpit y Docker (correo y pruebas)
- Git y GitHub (trabajo por ramas y sprints)

## Cómo trabajamos

Los controllers no llevan lógica (va en los services), sin DTO, y revisión por sprints.
