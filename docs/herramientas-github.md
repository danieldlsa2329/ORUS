# Herramientas de GitHub para ORUS
Revisado: 05-12-2026 · Estado: [I] investigado (licencias y alcance verificados en fuentes; nada instalado en clientes)

Criterios: sirve a nuestras ofertas, licencia compatible con vender servicios a clientes, mantenimiento activo, riesgo legal/operativo bajo.

## Decisión resumida
| Herramienta | Para qué nos sirve | Licencia | Decisión |
|---|---|---|---|
| **WhatsApp Cloud API oficial** (Meta) + ejemplos `fbsamples/whatsapp-api-examples` | Base del bot de citas y de cualquier bot por WhatsApp | API oficial de Meta | ✅ **Adoptar** como único canal WhatsApp para clientes |
| **anthropics/skills** | Skills listas para Claude Code (documentos Word/PDF/Excel, creación de servidores MCP, plantillas de skills) | Mayormente Apache 2.0; las de documentos son "source-available" | ✅ **Adoptar** en el entorno de trabajo de Daniel |
| **Claude Agent SDK** (`anthropics/claude-agent-sdk-python` / `-typescript`) | Construir agentes propios con el mismo bucle de Claude Code, para el nivel "Empresa" | Oficial de Anthropic; usa API key, no login de claude.ai | ✅ **Adoptar** cuando haya un caso que necesite agente (no antes) |
| **Activepieces** (`activepieces/activepieces`) | Automatizaciones visuales (formularios → hojas → correo/WhatsApp) para paquetes Esencial y complementos | Núcleo MIT; carpeta enterprise con licencia comercial | ✅ **Adoptar** como herramienta de automatización por defecto |
| **Chatwoot** (`chatwoot/chatwoot`) | Bandeja compartida para que el consultorio vea y tome conversaciones del bot | MIT | 🟡 **Evaluar** para el paquete Consultorio (requiere servidor) |
| **Cal.diy** (`calcom/cal.diy`) | Agenda/reservas autoalojada | MIT, pero el propio proyecto lo recomienda para uso personal, no producción | 🟡 **Evaluar**; para empezar, Google Calendar es más simple |
| **n8n** | Automatizaciones visuales | Sustainable Use License: no permite alojar en nuestra instancia los flujos de clientes sin licencia enterprise | 🟡 Solo si el cliente lo aloja él mismo |
| **Cal.com** (`calcom/cal.com`) | Agenda | AGPLv3 + partes comerciales | ❌ Evitar (obligaciones de código abierto o licencia comercial) |
| **Baileys / whatsapp-web.js / Evolution API con Baileys** | WhatsApp "no oficial" gratis | MIT / Apache, pero violan los términos de WhatsApp | ❌ **Prohibido para clientes**: riesgo de bloqueo permanente del número |

## Por qué estas decisiones
- **WhatsApp oficial siempre:** las librerías no oficiales imitan WhatsApp Web; funcionan, pero violan los términos de servicio y el número puede ser bloqueado sin aviso. Un cliente que pierde su número pierde a sus pacientes. Además hubo un paquete npm falsificado de Baileys que robaba credenciales.
- **Activepieces antes que n8n:** con n8n no podemos operar desde nuestra propia instancia los flujos de varios clientes sin licencia enterprise. Activepieces Community es MIT y sí lo permite.
- **Agent SDK solo con caso concreto:** regla del proyecto: agentes solo cuando su autonomía aporta una ventaja frente a un flujo simple.

## Cómo aplicarlo
### En la laptop de Daniel (Claude Code)
```
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```
Da a Claude Code las skills de Word, PDF, Excel y PowerPoint para propuestas e informes, y la guía para crear servidores MCP.

### En el repositorio
- El bot de citas real se construirá sobre la Cloud API oficial (ver `docs/diseno-bot-citas.md`, siguiente entregable).
- Automatizaciones de clientes: Activepieces (autoalojado o en la nube) — **requiere autorización de Daniel** antes de crear cuentas o servidores.

## Dependencias y costos a confirmar antes de prometer al cliente
| Dependencia | Costo | Estado |
|---|---|---|
| Cuenta Meta Business verificada del cliente + número dedicado | Gratis | Requisito del cliente |
| Mensajes WhatsApp (Perú) | ~S/ 0.10 por mensaje de utilidad fuera de ventana 24 h | [I] fuentes secundarias; confirmar en Meta |
| API de Claude para respuestas con IA | Por uso (tokens) | Por estimar con datos de prueba |
| Servidor (bot, Activepieces, Chatwoot) | S/ 20–80/mes según proveedor | [S] por cotizar |

## Fuentes principales
- github.com/fbsamples/whatsapp-api-examples · developers.facebook.com/docs/whatsapp/cloud-api
- github.com/anthropics/skills
- github.com/anthropics/claude-agent-sdk-python · github.com/anthropics/claude-agent-sdk-typescript
- github.com/activepieces/activepieces · activepieces.com/docs/about/license
- github.com/chatwoot/chatwoot
- github.com/calcom/cal.diy · github.com/calcom/cal.com
- docs.n8n.io/sustainable-use-license

---
## Actualización 05-12-2026: redes, contenido y web
| Herramienta | Para qué | Licencia / costo | Decisión |
|---|---|---|---|
| **Metricool** (conector ya conectado a Claude) | Programar en Instagram, Facebook y TikTok y medir resultados; Claude deja publicaciones **para revisión** | SaaS; [S] confirmar qué incluye el plan gratis | ✅ **Adoptar** para empezar: no requiere servidor |
| **Canva** (conector ya conectado) | Carruseles, portadas, piezas con la marca | Cuenta de Daniel | ✅ Adoptar |
| **Remotion** (`remotion-dev/remotion`) + skills oficiales | Videos con texto animado, hechos con código y la marca Kelto, sin cámara | Gratis para personas y empresas de hasta 3 personas, con uso comercial; al crecer, licencia de empresa | ✅ Adoptar en **Claude Code** |
| **Astro** (`withastro/astro`) | Web rápida y estática de Kelto, con blog | MIT | ✅ Adoptar en Claude Code |
| **GitHub Pages / Cloudflare Pages** | Publicar la web gratis | Gratis | ✅ Adoptar (requiere autorización para publicar) |
| **Postiz** (`gitroomhq/postiz-app`) | Programador de redes autoalojado con IA y servidor MCP | AGPL-3.0: uso interno permitido; si se modifica y se ofrece como servicio, hay que publicar los cambios | 🟡 Plan B si Metricool queda corto |
| **Mixpost Lite** (`inovector/mixpost`) | Programador autoalojado | MIT, pero Instagram y TikTok están en la versión Pro de pago | ❌ No conviene |

### Instalación en tu Claude Code (laptop, carpeta ORUS)
```
claude plugin marketplace add anthropics/skills
claude plugin install document-skills@anthropic-agent-skills
claude plugin marketplace add remotion-dev/claude-code-plugin
claude plugin install remotion@remotion
```
El plugin de Remotion se toma de una guía secundaria (tella.com, 27-08-2026). Si falla, la vía oficial es crear el proyecto con `npx create-video@latest --skills`.

## ¿Cuándo usar Claude Code y cuándo este chat?
| Trabajo | Dónde | Por qué |
|---|---|---|
| Estrategia, decisiones, textos, guiones, propuestas, contratos, investigación | **Chat** | Es conversación y documentos |
| Manual de marca, carruseles en Canva, programar en Metricool | **Chat** | Los conectores están aquí |
| **Web de Kelto** (Astro): construir, probar en tu laptop, publicar | **Claude Code** | Muchos archivos, servidor local, despliegue |
| **Bot real de WhatsApp** (Cloud API), pruebas, servidor | **Claude Code** | Código que se ejecuta y se prueba |
| **Videos con Remotion** (render en tu laptop) | **Claude Code** | Necesita Node y renderizar localmente |
| Automatizaciones (Activepieces), scripts para reutilizar contenido | **Claude Code** | Código y configuración |

Regla práctica: si el resultado es **código que corre**, va a Claude Code (abrir terminal en `Desktop\ORUS` y escribir `claude`). Si es **pensar, escribir o publicar contenido**, va al chat. Ambos leen el mismo `CLAUDE.md` y el mismo repositorio, así que no se pierde contexto.
