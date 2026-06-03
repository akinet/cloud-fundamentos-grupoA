# Ejercicio Cloud — [Nombre del grupo]
## 1. Nuestros datos
- Grupo: [A]
- Integrantes: [JLY IFA]
- Fecha: [03/06/2026]
## 2. Nuestra infraestructura Liferay actual (on-premise)
- Servidor de aplicaciones: [Wildfly]
- Base de datos: [Oracle, 19, Exadata...]
- Almacenamiento: [disco local, NAS...]
- Copias de seguridad: [como las haceis]
## 3. Tabla de responsabilidades: quién hace qué
Marcad con **X** quién es responsable en cada modelo.
| Tarea | On-Premise | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Instalar el sistema operativo del servidor | Nosotros | Nosotros | Proveedor | Proveedor |
| Aplicar parches de seguridad del SO | Nosotros | Nosotros | Proveedor | Proveedor |
| Actualizar Liferay a nueva version | Nosotros | Nosotros | Nosotros/Proveedor | Proveedor |
| Gestionar backups de la base de datos Liferay | Nosotros | Nosotros | Nosotros/Proveedor | Proveedor |
| Gestionar backups de la base de datos ESTILA | Nosotros | Nosotros | Nosotros/Proveedor | Proveedor|
| Renovar certificados SSL (HTTPS) | Nosotros | Nosotros | Proveedor| Proveedor |
| Escalar el servidor en picos de trafico | Nosotros | Nosotros | Proveedor | Proveedor |
| Monitorizar CPU y memoria del servidor | Nosotros | Nosotros | Nosotros/Proveedor | ¿Nosotros/Proveedor? |
| Configurar el firewall y la red | Nosotros | Nosotros | Proveedor | Proveedor |
| Instalar y configurar el balanceador | Nosotros | Nosotros | Proveedor | Proveedor |
| Gestionar el motor de busqueda (Elasticsearch) | Nosotros | Nosotros | Nosotros/Proveedor | Proveedor |
## 4. Nuestra recomendacion para ESTILA
- **Modelo elegido:** [PaaS]
- **Por que:** [Porque Liferay solo hará actulizaciones del producto y sólo ofrece SaaS/PaaS y Saas no tiene todo lo que necesitamos]
- **Tareas que dejaremos de gestionar nosotros:** [Ninguna - TI Muchas]
- **Tareas que seguiremos gestionando nosotros:** [Desarrollo - Monitorización más amplia]
