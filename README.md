# Barbería — Plantilla de reservas para pymes

Prototipo navegable de una web app de reservas para barberías y otras pymes de servicios. El primer caso de uso es **Barber Music 23** (San Ramón, Santiago de Chile).

> Estado: **maqueta / prototipo**. Las pantallas se pueden recorrer, pero no hay lógica real: los datos son de ejemplo y nada se guarda.

## Ver el prototipo

- **En tu computador:** descarga el repositorio y abre `index.html` con doble clic.
- **En línea:** conecta este repositorio a Netlify; publica `index.html` como página principal sin configuración extra.

La tipografía se carga desde Google Fonts, así que se ve mejor con internet.

## Qué se puede recorrer

**Vista cliente**
1. Bienvenida (primera visita) y mural con calificaciones, lista de espera y anuncios.
2. Frontis de la barbería en versión día, tarde y noche.
3. Calendario pegado en la puerta de vidrio: mes, semana y horas libres, tomadas o bloqueadas.
4. Registro con nombre, teléfono y apodo, más verificación con código OTP (simulada).
5. Elección de servicio y tag, estampado con sonido de scratch y globos de cómic.
6. Confirmación con la regla de modificación (30 minutos antes, una sola vez).
7. Servicios y productos, beneficios (sellos, referidos, tómbola), calificación, términos y contacto.

**Vista administrador** (botón arriba del teléfono)
- Agenda semanal con los tags de cada cliente y bloqueos (almuerzo, feriados, a domicilio).
- Estadísticas, alertas, clientes, moderación, tómbola, anuncios, frases y configuración de marca.

## Documentación

| Archivo | Contenido |
| --- | --- |
| [`docs/arquitectura.md`](docs/arquitectura.md) | Qué hace la app, roles, reglas del negocio y escalabilidad |
| [`docs/diseno.md`](docs/diseno.md) | Paleta, tipografía, frontis, tags y animaciones |
| [`docs/bitacora.md`](docs/bitacora.md) | Registro de decisiones y modelo de negocio |

## Stack previsto para la versión real

- **Pantallas:** web app instalable (PWA) publicada en Netlify.
- **Datos, inicio de sesión y notificaciones:** Firebase o Supabase.
- **Verificación:** código OTP por WhatsApp (API oficial de Meta) o SMS.
- **Modelo:** plantilla multi-negocio (multi-tenant). Lo propio de cada local es configuración, no código.

## Próximos pasos

- [ ] Validar el prototipo con el barbero.
- [ ] Confirmar precios y duraciones pendientes.
- [ ] Ilustraciones definitivas del frontis y del set de tags.
- [ ] Construir el MVP: registro OTP, calendario, agenda del administrador, catálogo y mural.

## Autor

Daniel Gutiérrez ([@JimDanniels](https://github.com/JimDanniels)) — Analista Programador.
