# Barber Music 23 — Diseño de la app

Documento 2 de 2. Define cómo se ve y se siente la app. La lógica y las reglas están en [`arquitectura.md`](arquitectura.md).

## Concepto

Una barbería urbana hecha cómic: música, calle y rap. La estética toma como inspiración general el estilo de animación alternativa (trazo a mano, tinta gruesa, textura gastada, aire punk), con personajes, íconos y logo 100% originales de Barber Music 23. No se usan personajes, logos ni imágenes de terceros.

Principio rector: el estilo acompaña, la función manda. Cada pantalla tiene un protagonista claro (el calendario, el mural, el catálogo) y el decorado nunca lo tapa.

## Paleta de colores

| Rol | Color | Uso |
| --- | --- | --- |
| Base oscura | Negro tinta `#16131a` | Fondos, trazos, botones normales, textos |
| Base clara | Blanco papel `#f7f4ef` | Hoja del calendario, tarjetas, textos sobre oscuro |
| Neutro | Gris piedra `#8d8a8f` / `#5f5c62` | Muralla de fondo, bordes, estados secundarios |
| Acento | Vino de la fachada `#84355a` | Solo momentos clave |

**Regla del acento:** el vino se usa poco y con intención. Va en el número **23** de la marca, en los botones de acción principal (Entrar, Enviarme el código, Ver horas disponibles, Estampar mi tag), en el sello gratis y en la franja de los avisos. El resto de la interfaz es negro, blanco y gris.

### Tonos de la fachada (luz de día)

| Código | Tono | Uso |
| --- | --- | --- |
| `#84355a` | Vino / magenta profundo | Acento principal, siempre con texto blanco encima |
| `#fba0ba` | Rosado claro (pared con sol) | Detalles mínimos dentro de los tags |
| `#926087` | Malva (pared en sombra) | Sombras del frontis |
| `#905d85` | Malva | Respaldo |

## Tipografía

- **Títulos y tags:** letra estilo rotulada o graffiti (en el prototipo, *Bangers*).
- **Textos y términos:** letra simple y legible (en el prototipo, *Archivo*).
- Máximo dos familias tipográficas en toda la app.

## Estilo gráfico

- Trazo negro grueso, como dibujado con tinta.
- Sombras planas desplazadas, sin degradados realistas.
- Elementos de calle y música: micrófono, parlante, lata de spray, poste de barbería, navaja, vinilo.
- Emblema simple: el poste de barbería dentro de un círculo. Los personajes en estilo cómic quedan para la etapa de ilustración.

## Frontis y calendario

- Frontis de la barbería dibujado en estilo cómic: fachada vino, letrero, poste y puertas de vidrio.
- El frontis cambia según la hora: día, tarde (luz cálida) y noche (letrero iluminado y persiana con "Cerrado").
- Botón visible "Ver horas disponibles"; también se puede tocar la puerta.
- Zoom a la puerta: la vista se acerca y el calendario llena la pantalla.
- El calendario va pegado al vidrio como una hoja con cinta: mes completo, semana y horas.
- Horas libres en blanco, tomadas con el tag del cliente y bloqueadas en negro.

## Tags de reserva

- Cada cliente elige un ícono como su firma: micrófono, parlante, spray, bebé (corte de niño), payasito, corona, navaja y vinilo.
- Al reservar, el tag se estampa como un timbre de notaría.

## Animaciones y sonido

- Bienvenida breve en la primera visita.
- Zoom a la puerta al reservar.
- Al estampar el tag: scratch de vinilo corto (con opción de silenciar) y globos de cómic con frases del barbero ("¡Vale!", "¡Nos vemos!", "¡Dios te bendiga!").
- Todas cortas y sin frenar el uso. Se respeta la preferencia de movimiento reducido del teléfono.

## Coherencia (sistema de diseño)

Un solo manual de estilo para todas las pantallas: misma paleta, tipografía, botones y títulos en la vista cliente y en el panel del administrador.

## Pendiente de definir

- Validar la paleta con el barbero.
- Ilustraciones definitivas del frontis y del set de tags.
