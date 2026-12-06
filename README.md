# Proyecto Django — Pintor Murillo Jauhdiel Omar
## U3P2 · Semana 6 — Autenticacion, sesiones y seguridad
Demo: https://u3p2-pintor-murillo-jauhdiel-omar.onrender.com/servicios/
- Registro, login y logout propios con django.contrib.auth (contraseñas con
hash).
- Mensajes de sesion en la plantilla base.
- Cada usuario solo ve, edita y elimina sus propios servicios
(filter y get_object_or_404 con propietario=request.user).
- Desplegado en Render con HTTPS, DEBUG=False y MySQL en Aiven.
## Prueba de aislamiento
Registre usuario_a y usuario_b y cree servicios con cada cuenta.
Cada usuario solo ve los suyos. Como usuario_b abri a mano
/servicios/<id de usuario_a>/editar/ y /eliminar/ y ambos respondieron 404.
