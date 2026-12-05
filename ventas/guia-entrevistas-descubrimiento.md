# Guía de entrevistas de descubrimiento
Versión 1 · 05-12-2026 · Estado: [C] construido, sin probar

## Objetivo
Decidir con evidencia cuál de las dos hipótesis merece el esfuerzo de los próximos 2 meses.

| | H1: Consultorios | H2: Empresas técnicas |
|---|---|---|
| Problema supuesto | Se pierden citas y pacientes por no responder WhatsApp a tiempo y por inasistencias | Cotizaciones lentas, clientes sin seguimiento e informes que consumen horas |
| A quién entrevistar | Psicólogos, dentistas, nutricionistas, fisioterapeutas con consulta privada propia (no empleados de clínica) | Gerentes, jefes comerciales o dueños de pymes que venden servicios o equipos técnicos: contratistas, proveedores industriales, consultoras, laboratorios |
| Cuántas | 5 | 5 |

## Reglas para entrevistar (importantes)
1. **No vendas ni muestres la demo** durante la entrevista. Estás investigando, no vendiendo. Si muestras la solución, la gente es amable y dice "qué bueno" aunque nunca pague.
2. **Pregunta por el pasado, no por el futuro.** "¿Qué pasó la última vez que...?" vale más que "¿Usarías...?".
3. **Busca números:** cuántas veces, cuánto tiempo, cuánto dinero.
4. **Habla 20%, escucha 80%.** Deja silencios.
5. Duración: 20–30 minutos. En persona, por videollamada o por llamada.
6. Al final pide permiso para volver a contactarlos.

## Cómo pedir la entrevista (mensaje modelo)
> Hola [nombre], estoy investigando cómo [los consultorios manejan sus citas / las empresas como la tuya manejan cotizaciones y seguimiento a clientes] para desarrollar una solución. No te voy a vender nada; solo quiero aprender de tu experiencia. ¿Me regalarías 20 minutos esta semana? Te lo agradecería mucho.

(Requiere tu autorización antes de enviarlo; lo envías tú.)

---

## H1 — Consultorios privados

**Contexto**
1. ¿Cuántos pacientes atiendes por semana, aproximadamente?
2. ¿Quién agenda las citas: tú, una asistente, una plataforma?
3. ¿Por dónde te contactan los pacientes nuevos? ¿Y los que ya atiendes?

**El problema**
4. Cuéntame cómo fue la última vez que un paciente te escribió para pedir una cita. ¿Qué pasó, paso a paso?
5. ¿Alguna vez respondiste tarde y el paciente ya no siguió? ¿Cuántas veces al mes crees que pasa?
6. En el último mes, ¿cuántos pacientes faltaron sin avisar o cancelaron a última hora?
7. ¿Cuánto cobras por sesión? (Con esto calculamos el costo de cada cita perdida.)
8. ¿Cuánto tiempo al día le dedicas a responder mensajes y coordinar horarios?

**Lo que ya intentaron**
9. ¿Qué has probado para resolverlo? (recordatorios manuales, AgendaPro, Doctoralia, asistente, Google Calendar)
10. ¿Qué te gustó y qué no de eso? ¿Lo sigues usando? ¿Por qué lo dejaste?
11. ¿Cuánto pagas hoy por herramientas o ayuda para tu agenda?

**Prioridad**
12. Si pudieras resolver una sola cosa de la parte administrativa de tu consulta, ¿cuál sería?

---

## H2 — Empresas técnicas

**Contexto**
1. ¿Qué venden y a quién? ¿Cuántas cotizaciones hacen al mes?
2. ¿Quién arma las cotizaciones y con qué herramientas? (Excel, Word, un sistema)
3. ¿Cuántas personas hay en el área comercial?

**El problema**
4. Cuéntame la última cotización que hicieron: desde que llegó el pedido hasta que se envió. ¿Cuánto tardó y qué pasos tuvo?
5. ¿Alguna vez perdieron una venta por responder tarde? ¿Recuerdas un caso? ¿De cuánto era?
6. Después de enviar una cotización, ¿cómo le hacen seguimiento? ¿Qué porcentaje se queda sin respuesta?
7. ¿Qué informes o documentos repetitivos preparan? (informes técnicos, reportes de avance, fichas, propuestas) ¿Cuántas horas al mes?
8. Si la persona que más sabe cotizar se va mañana, ¿qué pasa?

**Lo que ya intentaron**
9. ¿Qué han probado para hacerlo más rápido? (plantillas, CRM, ERP, ChatGPT)
10. ¿Qué funcionó y qué no?
11. ¿Cuánto gastan hoy en software o personal para esto?

**Prioridad y compra**
12. Si pudieran mejorar una sola cosa del proceso comercial, ¿cuál sería?
13. Si existiera una solución, ¿quién decidiría comprarla? ¿Cómo suelen aprobar ese tipo de gasto?

---

## Cierre (ambas)
- "¿Hay algo que no te pregunté y que debería saber?"
- "¿Conoces a otra persona con este mismo problema con quien pueda conversar?" (consigue referidos)
- "¿Puedo volver a escribirte cuando tenga algo para mostrarte?"

## Señales a registrar después de cada entrevista
| Señal | Fuerte | Débil |
|---|---|---|
| Frecuencia | Pasa cada semana | "A veces", "rara vez" |
| Costo | Da un número concreto de dinero o tiempo perdido | No sabe cuánto le cuesta |
| Intentos previos | Ya pagó o probó algo para resolverlo | Nunca intentó nada |
| Emoción | Se queja con ejemplos concretos | Responde por cortesía |
| Siguiente paso | Pide ver algo o acepta otra reunión | "Avísame cuando lo tengas" |

## Criterio de decisión
- Una hipótesis **pasa** si al menos 3 de 5 entrevistados muestran señales fuertes en frecuencia y costo, y al menos 1 acepta ver una demo o conversar sobre un piloto.
- Si pasan las dos, se elige la de **mayor costo del problema** y **mejor acceso al comprador**.
- Si no pasa ninguna, se revisan los aprendizajes y se formula otra hipótesis antes de construir.

Registrar cada entrevista en `ventas/registro-entrevistas.csv`.
