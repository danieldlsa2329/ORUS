# Kelto

**IA práctica para tu negocio, sin humo.**

Kelto ayuda a negocios peruanos escépticos, sean pequeños, medianos o grandes, a entender por qué y cómo ir incorporando inteligencia artificial, con ejemplos concretos, números reales y sin promesas exageradas. Educa con contenido y vende soluciones concretas. La primera es **Kelto Citas**: asistente de WhatsApp, reservas y recordatorios para consultorios.

La marca debe sentirse **cercana, cálida y confiable**: alguien que te explica la IA con paciencia y con tu propio negocio como ejemplo, no una empresa de software que te vende futuro.

**Nuestra audiencia duda, y tiene razón en dudar.** No la ridiculizamos ni la asustamos ("o te subes a la IA o desapareces"). Le respondemos sus miedos con hechos y le mostramos el primer paso pequeño.

Este es un sistema inicial y pequeño, creado desde cero el 05-12-2026 sin piezas previas. Contiene logo, colores, tipografía, espaciado, radios y tono de voz. Todavía no tiene componentes.

## Fundamentos de contenido: cómo habla Kelto

- **Tutea, con respeto.** "Tus pacientes reservan solos, tú atiendes tranquilo." En contratos y propuestas formales se usa "usted".
- **Habla de resultados, no de tecnología.** Decimos "nadie se queda sin respuesta de noche", no "chatbot con IA conversacional 24/7".
- **Reconoce la duda antes de responderla:** "Es normal desconfiar. Veamos un caso concreto."
- **Honesto sobre los límites:** también decimos qué *no* conviene automatizar.
- **Frases cortas y concretas, con números cuando se pueda:** "Recordatorio 24 h antes", "Instalado en 10 días hábiles".
- **Sin promesas que no podemos medir.** No decimos "duplica tus pacientes". Sí decimos "menos inasistencias, y te lo mostramos en un informe mensual".
- **Nunca habla de salud ni diagnostica.** Kelto organiza la agenda; lo clínico es del profesional.

| Sí | No |
|---|---|
| "Tu asistente responde mientras tú atiendes." | "Revoluciona tu consultorio con IA de última generación." |
| "Reserva en 1 minuto, desde WhatsApp." | "Solución omnicanal disruptiva." |
| "¿Te mostramos cómo funciona en 15 minutos?" | "¡¡No te lo pierdas!! 🚀🔥" |
| "¿Miedo a que la IA se equivoque? Por eso una persona revisa lo importante." | "La IA lo hace todo sola, olvídate del trabajo." |
| "Empieza por una tarea que repites todos los días." | "Si no usas IA, tu negocio va a morir." |

Emojis: como máximo uno por mensaje, y solo en redes o WhatsApp (✅ 📅). Nunca en propuestas.

## Fundamentos visuales

**Color.** La página se apoya en `arena` como fondo. `salvia` es el color de la marca y aparece en el logo, los botones primarios y los bloques destacados. `coral` es un acento escaso: el punto del logo, una insignia, un detalle. Si una pieza tiene mucho coral, pierde la calma.
- Proporción orientativa: 60% `arena` o `papel`, 30% `salvia` y `salvia-tinte`, 10% `coral`.
- El texto va siempre en `tinta` o `tinta-suave` sobre fondos claros, y en `papel` sobre `salvia`.
- Coral como texto solo en tamaño grande. Para enlaces usa `coral-texto`.

**Tipografía.** Nunito (Google Fonts), una familia redondeada y amable.
- Títulos en peso 800 (`display`, `h1`) o 700 (`h2`).
- Texto en 400 (`cuerpo`, 17 px para que se lea bien en celular).
- Nunca más de dos pesos en una misma pieza.

**Formas.** Todo es redondeado:
- tarjetas y burbujas con `radio-md` (16 px), que es el mismo radio del logo;
- botones y chips siempre en píldora (`radio-pill`);
- sin esquinas rectas, sin sombras duras. Para separar, usa `borde` o un cambio de fondo.

**Espacio.** Generoso. Las secciones respiran con `esp-12` y las tarjetas llevan `esp-6` de relleno. Ante la duda, deja más espacio.

**Imágenes.** Fotos reales de consultorios peruanos, con luz natural y tonos cálidos. Personas atendiendo o usando el celular con calma. Evitar robots, cerebros digitales, fondos azul neón y fotos de banco de imágenes con sonrisas forzadas.

## Logo

El símbolo es una burbuja de chat (la conversación por WhatsApp) con un check (cita confirmada) y un punto coral (aviso o recordatorio). Al lado va el nombre "kelto" en minúsculas, en Nunito 800.

- `assets/Logos/kelto-logo.svg`: versión principal, sobre `arena` o `papel`.
- `assets/Logos/kelto-logo-blanco.svg`: versión para fondos `salvia`.
- `assets/Logos/kelto-mark.svg`: solo el símbolo. Para avatar de WhatsApp, foto de perfil y favicon.

**Reglas del logo:**
- No cambiar sus colores.
- No estirarlo.
- No ponerle sombra.
- No usarlo sobre fotos sin un fondo liso detrás.
- Dejar alrededor un espacio libre igual a la altura del punto coral.

## Iconografía

Íconos de línea con trazo de 2 px y extremos redondeados, en `salvia` o `tinta`. Encajan con el check del logo. Se recomienda el set Lucide (licencia ISC), por ejemplo `calendar-check`, `message-circle`, `bell`, `clock`. Los íconos de relleno o de colores no son de la marca.

## Para quien construye con este sistema

- Carga Nunito desde Google Fonts (pesos 400, 700 y 800).
- Usa los nombres de token tal cual. Por ejemplo, `var(--salvia)` para el botón primario y `var(--arena)` para el fondo.
- Los colores son de un solo tema (claro). Todavía no hay tema oscuro.
- Lo que falta, para una próxima versión: componentes (botón, tarjeta, burbuja de chat, formulario de reserva), tema oscuro y una plantilla de piezas para redes.
