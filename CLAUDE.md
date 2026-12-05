# ORUS — contexto para Claude Code

## Qué es este proyecto
Empresa peruana de servicios de inteligencia artificial para empresas, fundada por Daniel de la Sota (psicólogo, estudiante avanzado de ingeniería civil, experiencia técnico-comercial). Claude actúa como socio de trabajo: investiga, construye, prueba y ayuda a vender. Daniel toma las decisiones comerciales, financieras y contractuales.

## Reglas de trabajo
- Idioma: español. Moneda para proyecciones: soles (S/).
- Distinguir siempre: [I] investigado · [S] supuesto · [C] construido · [P] probado con clientes reales.
- Pedir autorización a Daniel antes de: enviar comunicaciones externas, contratar servicios, generar gastos, publicar contenido, conectar sistemas productivos o modificar datos de un cliente.
- Demos y pruebas solo con datos ficticios o autorizados.
- Datos de cada cliente separados en `clientes/<cliente>/`. Nunca subir datos personales o de salud de clientes al repositorio público. Ley 29733 (datos personales) aplica.
- Diseñar el proceso antes de automatizarlo. Agentes solo cuando su autonomía aporte una ventaja concreta frente a un flujo simple.
- Procesos que afectan dinero, precios, compromisos comerciales o datos sensibles llevan revisión humana.

## Stack técnico (ver docs/herramientas-github.md)
- WhatsApp: solo Cloud API oficial de Meta. Prohibido Baileys, whatsapp-web.js o cualquier cliente no oficial en proyectos de clientes.
- Automatizaciones: Activepieces (núcleo MIT). n8n solo si el cliente lo aloja.
- Agentes: Claude Agent SDK, solo cuando haya un caso que lo justifique.
- Skills de Claude Code: anthropics/skills (documentos, MCP).
- Antes de adoptar una dependencia nueva: revisar licencia y si permite operar para clientes.

## Estructura
- `docs/` — documento maestro, decisiones, investigación.
- `demos/` — prototipos demostrables (datos ficticios).
- `ofertas/` — fichas de oferta, precios, propuestas modelo.
- `ventas/` — guías de entrevista, guiones, objeciones, seguimiento.
- `clientes/` — una carpeta por cliente (confidencial; no versionar datos sensibles).

## Estado actual (05-12-2026)
- Alcance: servicios desde profesionales independientes hasta empresas grandes (ver `ofertas/catalogo-servicios.md`); se vende primero a independientes y pequeños negocios.
- Hipótesis 1: asistente de citas por WhatsApp + página + recordatorios para consultorios privados.
- Hipótesis 2: automatización de cotizaciones, seguimiento e informes para empresas técnicas.
- Sin evidencia comercial todavía. Próximo paso: entrevistas de descubrimiento.
- Marca: **Kelto** (decidida 05-12-2026; registro Indecopi después). Dominio: **holakelto.com** (Hostinger, 05-12-2026). Usuario en redes: @holakelto.
- Posicionamiento (05-12): marca madre que educa a negocios escépticos sobre IA ("IA práctica para tu negocio, sin humo"); Kelto Citas es el primer producto. Ver `docs/estrategia-marca-y-contenido.md`.
- Canales: web (centro), Instagram + Facebook (Meta Business Suite), TikTok, WhatsApp Business. Programación con Metricool; nada se publica sin aprobación de Daniel.
- Prioridad actual: kit de ventas. Paso 1 cerrado y aprobado: `ofertas/ficha-oferta-kelto-citas.md`. Paso 2 hecho: identidad en `marca/` y demo con la marca. Siguiente: paso B (Daniel crea cuentas) y paso C (web en Claude Code).
- Ver `docs/documento-maestro.md`.
