# ORUS – Documento maestro del negocio
Última actualización: 05-12-2026
Copia de trabajo. La versión de referencia vive en el proyecto ORUS de Claude (claude/plan-negocio-orus.md).

Leyenda: [I] investigado · [S] supuesto · [C] construido · [P] probado con clientes reales

## 1. Objetivo
- Empresa peruana de servicios de IA para empresas, rentable y con varios sectores.
- Meta inmediata: cubrir Claude Max 20x ($200/mes ≈ S/ 700 netos/mes).
- Medida de avance: problemas validados, pilotos pagados, resultados demostrables, clientes satisfechos, márgenes sostenibles.

## 2. Decisiones
| Fecha | Decisión | Motivo |
|---|---|---|
| 05-12 | Descartar vender a Geomecánica | Decisión del fundador |
| 05-12 | Descartar trading con bots de memecoins | Alto riesgo, no recurrente |
| 05-12 | H1: citas por WhatsApp para consultorios | Fácil de demostrar; red de psicólogos |
| 05-12 | H2: cotizaciones/seguimiento/informes para empresas técnicas | Experiencia y acceso del fundador |
| 05-12 | Marca de producto propia, paraguas | Visión de largo plazo |
| 05-12 | Nombre pendiente; Kelto pasa Indecopi + dominio + web | Kova y Talvo descartados por choques |
| 05-12 | **Marca: Kelto.** El registro en Indecopi y el dominio se hacen después | Prioridad: armar todo lo necesario para vender |
| 05-12 | **Dominio: holakelto.com** (comprado por Daniel en Hostinger). Usuario en redes: @holakelto | Correo y web con dominio propio desde el inicio |

## 3. Evidencia comercial
- Ninguna todavía.

## 4. Ofertas (propuestas, NO validadas)
Detalle en `ofertas/ficha-oferta-kelto-citas.md`.

| | Esencial | Individual | Consultorio | Clínica |
|---|---|---|---|---|
| Instalación | S/ 490 [S] | S/ 990 [S] | S/ 1,690 [S] | desde S/ 4,000 [S] |
| Mensualidad | S/ 79 [S] | S/ 179 [S] | S/ 349 [S] | desde S/ 690 [S] |
| Margen mensual estimado | 58% | 61% | 61% | — |

## 5. Costos preliminares
- WhatsApp API Perú (oct-2026): S/ 0.0998 por mensaje de utilidad y servicio; 1,000 respuestas de servicio/mes gratis [I, confirmar en Meta].
- Operación por cliente: S/ 40–80/mes [S]. Falta: horas de instalación, soporte, retrabajo, consumo de modelo.
- Marca Indecopi: S/ 534.99 primera clase, S/ 533.30 adicional; 25% dscto. REMYPE [I].
- Dominio .pe: S/ 110/año [I] (no comprado).
- Dominio holakelto.com: comprado en Hostinger el 05-12-2026 [C]. Vence 05-12-2027; renovación US$ 19.99 + US$ 3.84 de impuestos = US$ 23.83/año [I]. Renovación automática, privacidad WHOIS, bloqueo de transferencia y 2FA activados.
- Correo: contacto@holakelto.com en Zoho Mail Forever Free (S/ 0, hasta 5 buzones) [C, probado 05-12]. DMARC en p=none; endurecer a p=quarantine en unas semanas.

## 6. Construido
- [C] demos/consultorio-citas: asistente simulado por reglas + agenda en vivo. No conectado a WhatsApp.

## 7. Legal
- Facturar por Grupo Adventor (confirmar régimen).
- Ley 29733: cliente titular de datos, ORUS encargado del tratamiento. Bot solo agenda, sin datos clínicos.
- Marca: Decisión 486 CAN art. 136 a).

## 8. Pendientes
- Entrevistas de descubrimiento (5 por hipótesis).
- Datos del fundador: horas/semana, presupuesto inicial.

## 9. Próxima acción
- Guía de entrevistas de descubrimiento (Claude) → entrevistas (Daniel).
