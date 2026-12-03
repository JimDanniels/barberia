# Barber Music 23 — Arquitectura de la app

Documento 1 de 2. Define qué hace la app, quién la usa y con qué reglas. El diseño visual va en [`diseno.md`](diseno.md).

## Objetivo

Reemplazar la agenda por llamada y WhatsApp por una web app (una página que funciona como app en el teléfono) donde el cliente reserva solo y el barbero administra todo desde un panel. Tres pilares: organización, interacción y confianza. La app no cobra ni procesa pagos; solo muestra precios y gestiona reservas.

## Base técnica

- Hosting y base de datos en Firebase o Supabase (servicios en la nube con plan gratuito).
- Acceso desde el navegador; funciona igual en iPhone y Android.
- Notificaciones push (avisos que llegan al teléfono aunque la app esté cerrada).
- Las reservas se guardan con una transacción (operación de todo o nada) para que dos personas no tomen la misma hora.
- Envío del OTP por WhatsApp con la API oficial de Meta (WhatsApp Business Platform): requiere cuenta de negocio, un número exclusivo para la app y una plantilla de autenticación aprobada. Una función en la nube genera el código, lo guarda unos minutos, lo envía y lo compara. Costo por mensaje según la tarifa vigente de Meta para Chile (por confirmar).

## Parte 1 — Usuario (cliente)

### Flujo de uso

1. **Primera visita:** bienvenida con animación breve y luego el mural de calificaciones.
2. **Exploración libre:** cualquiera puede ver el frontis, el calendario y el catálogo sin registrarse.
3. **Registro (al elegir una hora):** nombre, teléfono y apodo. Verificación con código OTP de un solo uso, por WhatsApp (preferido) o SMS. Sin usuario ni contraseña. Se paga solo al crear la cuenta o al volver a verificarse (cambio de teléfono, datos borrados u otro dispositivo). Límite de 3 códigos por número por hora. La sesión queda guardada en el teléfono.
4. **Visitas siguientes:** la app abre directo en el calendario, con acceso al mural.
5. **Reserva:** elige servicio, hora libre, su tag (ícono personal) y puede dejar un mensaje, por ejemplo que el corte es para un niño. Acepta los términos y condiciones con una casilla.
6. **Confirmación:** mensaje que recuerda que puede modificar su hora una sola vez, en los 30 minutos previos al corte.
7. **Después del corte:** pregunta "¿Qué tan satisfecho estás con el servicio?" con 5 estrellas y comentario opcional.

### Pantallas del usuario

- **Bienvenida** (solo la primera vez).
- **Mural de calificaciones:** promedio de estrellas con la cantidad de opiniones (ej. "4,8 de 5 según 120 clientes") y comentarios. Solo comentan clientes ya atendidos.
- **Registro / inicio de sesión** con OTP.
- **Frontis y calendario de reservas** con horas libres, ocupadas y bloqueadas.
- **Lista de espera** (extra): si un día está lleno, el cliente se anota; si alguien modifica su hora, se avisa al primero de la lista. Se muestra cuántas personas esperan (ej. "12 en espera") y aparece también en el mural, con acceso directo al calendario.
- **Catálogo de servicios con precios:** corte (12.000), corte de niño, barba, líneas y diseños, limpieza facial, kit completo, a domicilio. Promociones marcadas.
- **Galería de cortes** por estilo: fade, low fade, navaja, copete, barba.
- **Vitrina de productos:** foto, descripción, precio y botón que abre WhatsApp con el pedido escrito.
- **Mis beneficios:** tarjeta de sellos, código de referido y estado en la tómbola.
- **Anuncio general:** solo aparece cuando el administrador lo activa.
- **Términos y condiciones.**
- **Contacto:** botón de WhatsApp de respaldo y mapa (Av. El Parrón 1499, San Ramón).

## Parte 2 — Administrador (barbero)

Acceso con usuario y contraseña. La contraseña se guarda con hash (se puede verificar, pero nadie puede leerla).

### Pantallas del administrador

- **Agenda semanal:** horas reservadas y libres, desde el primer corte hasta el cierre. Muestra el tag y el mensaje de cada cliente. Puede crear, mover o cancelar reservas, y definir el horario por día.
- **Dashboard de estadísticas:** cortes por día y mes, horarios más llenos, estilos más pedidos, clientes que vuelven y promedio de calificaciones semanal y mensual.
- **Alertas:** calificación de 2 estrellas o menos; aviso 10 minutos antes de cada corte; aviso cuando un cliente modifica su hora.
- **Clientes:** ficha con historial de visitas y sellos acumulados.
- **Servicios y productos:** editar precios, duraciones, promociones y descuentos.
- **Fidelización:** sellos, referidos y sorteo de la tómbola con un clic.
- **Comentarios:** puede ocultar comentarios ofensivos, no borrar los negativos.
- **Anuncios:** interruptor para activar un aviso general, con fecha de término opcional.
- **Frases del barbero:** crea y edita las frases que aparecen en globos de cómic al estampar un tag; la app elige una al azar.

## Reglas del negocio

- **Modificación:** se habilita desde 30 minutos antes del corte hasta el minuto previo, una sola vez por reserva. La hora liberada queda disponible al tiro y se avisa al barbero y a la lista de espera.
- **Inasistencia sin aviso:** puede tener un cargo, conversado directamente con el barbero según cada cliente. Se informa por escrito en los términos.
- **Tarjeta de sellos:** 6 cortes mensuales, el 7º gratis.
- **Referidos:** el cliente que trae a un amigo nuevo y el amigo obtienen 30% de descuento en el primer corte del amigo. Se valida con el teléfono.
- **Tómbola:** quienes completan 6 cortes participan en un sorteo cada 2 o 3 meses por un servicio completo. El ganador se publica.
- **Duración por servicio:** cada servicio bloquea en el calendario el tiempo que dura. Corte: 1 hora. Kit completo: 2 horas. Resto por confirmar.
- **Bloqueos:** el administrador puede bloquear horas o días completos (almuerzo, feriados, vacaciones).
- **A domicilio:** el barbero marca "A domicilio" con hora de inicio y término; ese tramo queda bloqueado para todos, aparece un aviso en la app y se envía una notificación push gratuita a los clientes registrados.
- **Niños:** los reserva un adulto desde su cuenta; el menor no se registra.
- **Apodo visible:** en la lista de espera aparece el apodo del cliente, no su nombre real. Se puede cambiar una sola vez. El nombre real solo lo ve el administrador, que puede editar o bloquear apodos ofensivos.
- **Bloqueo de números:** el administrador puede bloquear un teléfono; ese cliente ya no puede registrarse ni reservar. Si vuelve con otro número, el barbero decide en persona si lo atiende.
- **Fuera de la app:** pagos y manicure/pedicure.

## Términos y condiciones (contenido)

Regla de modificación, posible cargo por inasistencia, bases de la tómbola y de los referidos, aviso de privacidad (para qué se usan el nombre y el teléfono) y derecho de la barbería a suspender cuentas y no atender a un cliente.

## Escalabilidad: plantilla para otras pymes

La app se construye como plantilla multi-negocio (multi-tenant: un solo sistema que atiende a varios negocios, cada uno con sus datos separados). Barber Music 23 es el primer cliente.

- **Todo lo propio de cada negocio es configuración, no código:** nombre, logo, paleta, ilustración del frontis, frases, servicios, precios, duraciones, horarios y términos.
- **Nombres genéricos en el código:** servicio, profesional, local. Los textos visibles ("Agenda tu corte", "Agenda tu manicure") salen de la configuración.
- **Datos separados:** cada registro lleva el identificador de su negocio, y las reglas de seguridad impiden ver datos de otro.
- **Dirección propia:** cada negocio con su subdominio o dominio.
- **Base común:** reservas, OTP, mural, fidelización, lista de espera y panel se programan una vez y sirven a todos.
- **Escalable dentro del local:** soporte para varios profesionales con agenda propia.
- **Fácil y sin costo para el cliente final:** web app instalable en la pantalla de inicio, pensada primero para teléfono.

## Pendiente de confirmar con el barbero

- Precios de barba, kit completo, corte de niño y domicilio.
- Qué servicios siguen vigentes.
- Si se reinicia la tarjeta de sellos al saltarse un mes.
