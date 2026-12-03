# Barber Music 23 — Bitácora de diseño del producto

Registro de las decisiones tomadas al definir la app de reservas para la barbería Barber Music 23 (San Ramón, Santiago). Etapa actual: alcance y diseño cerrados, con prototipo navegable; aún no se construye la versión real.

## 1. Punto de partida

- La barbería agenda hoy por llamada y WhatsApp a un número de atención, y muestra su trabajo en Instagram (@barbermusic23).
- Idea inicial: usar un teléfono Android siempre encendido como servidor y base de datos.
- Conclusión: es posible (Termux, SQLite, túnel), pero frágil para un negocio real. Se decide usar hosting en la nube con plan gratuito: **Firebase o Supabase**.
- Formato: web app instalable, accesible desde iPhone y Android, sin tiendas de apps.

## 2. Enfoque del producto

Tres pilares: **organización** (reservas y agenda), **interacción** (fidelización y notificaciones) y **confianza** (calificaciones, términos y galería). Dos roles: cliente y barbero (administrador).

## 3. Decisiones de funcionalidad

- **Sin pagos dentro de la app.** Solo se muestran precios (corte: 12.000).
- **Registro:** nombre, teléfono y apodo, con OTP por WhatsApp o SMS. Sin contraseña. Máximo 3 códigos por número por hora.
- **Flujo:** bienvenida y mural la primera vez; luego, directo al calendario. El registro se pide recién al elegir una hora.
- **Reservas:** transacción para evitar dobles reservas. Servicio, tag y mensaje opcional.
- **Duraciones:** corte, 1 hora; kit completo, 2 horas.
- **Modificación:** desde 30 minutos antes del corte, una sola vez.
- **Inasistencia:** posible cargo, conversado con el barbero.
- **Niños:** los reserva un adulto desde su cuenta.
- **Fidelización:** sellos (6 cortes, el 7º gratis), referidos (30% para ambos) y tómbola cada 2 o 3 meses.
- **Mural:** 5 estrellas con promedio y cantidad de opiniones; se ocultan solo los comentarios ofensivos.
- **Lista de espera:** apodos y cantidad de personas, con acceso desde el mural.
- **Fuera de alcance:** manicure y pedicure.

## 4. Panel del administrador

- Agenda semanal y bloqueo de horas o días.
- Modo "A domicilio" con aviso y notificación push.
- Dashboard, alertas, moderación de apodos y bloqueo de números.
- Anuncios activables y frases propias al azar.

## 5. Términos y condiciones

Regla de modificación, posible cargo por inasistencia, bases de la tómbola y referidos, privacidad y derecho de admisión. Se aceptan con una casilla.

## 6. Decisiones de diseño

- Estética de cómic alternativo con trazo a mano, con personajes e íconos originales.
- Base negro, blanco y gris; el vino de la fachada solo en momentos clave y en el **23**.
- El calendario va en la puerta de vidrio del frontis (reemplazó la idea del refrigerador de los 90).
- Frontis de día, tarde y noche; zoom a la puerta; tag estampado con scratch y globos de cómic.
- Tras revisar el primer prototipo: se redujo el magenta, se cambió el emblema por el poste de barbería y el calendario quedó accesible sin registro.

## 7. Escalabilidad

Plantilla multi-negocio (multi-tenant). Lo propio de cada local es configuración y no código, con nombres genéricos (servicio, profesional, local). Sirve para barberías, manicure u otras pymes.

## 8. Modelo de negocio

- **Arriendo, no venta (SaaS):** el código, el hosting y la base de datos quedan a nombre del programador; el negocio paga por usar el servicio.
- **Mensualidad inicial:** 25.000 pesos por negocio. Incluye hosting, errores, ajustes menores y mejoras generales. Funciones nuevas o rediseños grandes se cotizan aparte.
- **Referido entre pymes:** si una recomienda a otra, pagan 35.000 entre las dos. Si una deja de pagar, la otra vuelve al precio completo.
- **Referencias (dic. 2026):** freelance en Chile entre 25.000 y 80.000 por hora (junior, 15.000 a 25.000). AgendaPro: 15.900 y 34.900 al mes. AgendaBarber: 35.000 al mes.
- **Costos del programador:** planes gratuitos al inicio, OTP por cliente nuevo, dominio anual y planes pagados al crecer. Boletas o facturas en el SII.
- **Principio:** la mensualidad se justifica por servicio real (infraestructura, seguridad, respaldos y soporte), nunca por fallas provocadas.

## 9. Próximos pasos

1. Publicar el prototipo en Netlify desde este repositorio.
2. Mostrarlo al barbero para validarlo.
3. Confirmar precios, duraciones y la regla de sellos.
4. Construir el MVP.
