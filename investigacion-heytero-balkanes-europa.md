# Investigación: ¿Vale la pena adaptar Tero (heytero.app) para los Balcanes y Europa?

> Fecha de investigación: 2 de diciembre de 2026  
> Fuente principal: navegación completa de https://heytero.app/ (Playwright) + research de mercado (web).  
> Archivo generado por el agente de investigación.

---

## 1. Veredicto ejecutivo

**Sí, vale la pena — pero no como un simple "port" de Argentina a Europa.** Tero tiene un concepto muy sólido y diferenciado (asistente personal que vive en el chat, audio-first, sin app, con "nidos" compartidos) que encaja con cómo vive la gente en los Balcanes y en Europa. Sin embargo, para que funcione ahí hay que resolver **tres cosas antes de tocar código**:

1. **Canal**: en los Balcanes el rey es **Viber**, no WhatsApp. En el resto de Europa domina WhatsApp, pero Telegram es fuerte en el Este y entre usuarios preocupados por privacidad. Hay que abstraer el canal.
2. **Cumplimiento**: GDPR + EU AI Act + pagos en euros (Stripe/SEPA, no Mercado Pago). Sin esto no se puede operar legalmente.
3. **Precio local**: €14,99 (equivalente al Tero+ argentino) es caro para Serbia/Bulgaria. Hay que tener tiers por región.

Si se hace bien, los Balcanes son una **playa de desembarco excelente** (Viber con 90%+ de penetración, competencia de asistentes personales casi inexistente, precio bajo de adquisición) y Europa Occidental una **segunda ola** sobre WhatsApp.

---

## 2. Qué es Tero (lo que se encontró en heytero.app)

### 2.1 Propuesta de valor

- **"No es una app. Es un contacto de WhatsApp."** El usuario no descarga nada: agrega a Tero como contacto y le habla por audio o texto.
- Tero **transcribe audios** (OpenAI), **entiende** con IA (Claude/Anthropic + herramientas propias), **guarda** la agenda en Postgres (Supabase) y **avisa a tiempo** con un reloj que revisa la agenda cada minuto.
- **"Nidos"**: agendas compartidas (pareja, familia, amigos, grupos del cole) donde varios ven y suman eventos; cada uno sigue en su propio chat con Tero.
- **Nido grupo** (plan Full): hasta 50 personas con hasta 4 organizadores (grado, club, equipo).
- **Panel web** (`/panel/`) "Mi semana" con vista día/semana/mes, filtros por nido, pendientes, listas, chat con Tero.
- **PWA** (`/app`) para recibir notificaciones sin descargar app.

### 2.2 Funciones observadas

| Función | Detalle |
|---|---|
| Captura por audio/texto/foto/PDF | Turnos, tareas, recordatorios, listas, datos a recordar |
| Detección de choques | "Ojo: se pisa con X. ¿La paso a las 12?" |
| Resumen "Buen día" a las 8 | Todo lo de hoy en un mensaje |
| Aviso 1 hora antes de cada cosa | Con botones "Listo / En 15 min" |
| Rutinas y remedios | Pastilla de la noche, análisis en ayunas, etc. |
| Cumples recurrentes | "Todos los años, el 11 te recuerdo el regalo" |
| Contactos | "Invitala al nido familia" + link |
| Listas compartidas | Súper, regalos, pendientes |
| Borrado total | "Borrá mi cuenta" |
| Google Calendar | "Muy pronto" |
| Clima | Open-Meteo para el resumen del día |

### 2.3 Modelo de negocio

- **Gratis**: escribís por WhatsApp, avisos/resúmenes/nidos por **notificación de la app PWA**; hasta 3 mensajes de Tero por mes por WhatsApp; nidos de hasta 2 personas.
- **Tero+**: $14.990 ARS/mes — todo por WhatsApp, avisos y rutinas sin tope, nidos sin tope + nido grupo, Google Calendar (pronto). Uso justo de 300 mensajes de Tero/mes.
- **Pago anual**: 10 meses por 12.
- Pagos con **Mercado Pago** (solo LatAm). Cancelación cuando quieras. Arrepentimiento 10 días (Ley 24.240 Argentina).

### 2.4 Métricas de lanzamiento (según la home)

- Lanzado el **4 de noviembre de 2026** (sin prensa, boca en boca).
- Pico de **461 personas nuevas en un día** (27 de noviembre).
- "23 días" de vida al momento de la captura.
- Los contadores de la home se renderizan en cliente (aparecen en 0 en el snapshot; son dinámicos).
- Testimonios reales en X (Twitter) de usuarios argentinos (+45, madres, etc.).

### 2.5 Stack técnico (según /proyecto/ y /privacidad/)

| Capa | Proveedor | Ubicación |
|---|---|---|
| Mensajería | Meta WhatsApp Cloud API (oficial) | EE.UU. y otros |
| Transcripción audio | OpenAI | EE.UU. |
| Comprensión/agenda | Anthropic Claude (con herramientas propias) | EE.UU. |
| Base de datos | Supabase (Postgres) | EE.UU. |
| Web/panel | Vercel | EE.UU. y otros |
| Pagos | Mercado Pago | Argentina |
| Clima | Open-Meteo | Europa |
| Email | Forward Email | EE.UU. |
| Google Calendar | Google | EE.UU. y otros |

### 2.6 Privacidad (puntos fuertes)

- Los audios **no se guardan**: se pasan a texto y se descartan.
- No lee otros chats; solo ve lo que le mandás.
- No entrena modelos con tus datos; no vende datos; no publicidad.
- Borrado total con un mensaje ("borrá mi cuenta").
- Términos y privacidad aún en "borrador en revisión" (asistidos por IA, falta abogado).

### 2.7 Páginas del sitio (sitemap)

`/`, `/proyecto/`, `/notas/` (+ 3 artículos), `/panel/` (demo disponible), `/app`, `/terminos/`, `/privacidad/`, `/arrepentimiento/`, `/reportar/`.

---

## 3. Mercado objetivo: Balcanes y Europa

### 3.1 Quién manda en mensajería (por región)

| Región / País | App #1 | Notas clave |
|---|---|---|
| **Serbia** | **Viber** (~90% penetración) | Viber es la app por defecto; WhatsApp secundario |
| **Bulgaria** | **Viber** (~90%) | Igual que Serbia |
| **Grecia** | **Viber** (~90%) | Fuerte tradición Viber |
| **Bosnia y Herzegovina / Montenegro / Macedonia del Norte** | **Viber** (dominante) | Cluster balcánico Viber |
| **Ucrania** | **Viber** (97,7% share) | 20% de todos los mensajes de Viber son ucranianos |
| **Belarús / Moldova** | **Viber** | Viber #1 histórico |
| **Rusia** | Viber / Telegram / WhatsApp | Viber top 3; Telegram muy fuerte |
| **España** | **WhatsApp** (85%) | Telegram 30% |
| **Italia** | **WhatsApp** (75%) | Telegram 30% |
| **Alemania** | WhatsApp (dominante) | RCS creciendo |
| **Francia** | RCS/Messenger/WhatsApp | WhatsApp ~40% |
| **Reino Unido** | **WhatsApp** (85%) | Telegram 35% |
| **Países Bajos / Bélgica** | WhatsApp / Apple Messages | Viber bajo |
| **Escandinavia** | Messenger / WhatsApp | Telegram moderado |
| **Europa en general** | WhatsApp ~80% de europeos envían textos por WhatsApp | "WhatsApp problem" (Keating): dependencia europea de una app de Meta |

Fuentes: Wikipedia/Viber, Infobip "most popular messaging apps by country", Sinch 2025, Similarweb, World Population Review.

### 3.2 Implicaciones directas para Tero

- **Balcanes = Viber country.** Lanzar solo por WhatsApp en Serbia/Bulgaria/Grecia es dejar afuera al 90% del mercado. **Viber no es opcional ahí, es el canal principal.**
- **Europa Occidental = WhatsApp country.** El concepto de Tero viaja bien tal cual (audio, sin app, nidos).
- **Europa del Este (Ucrania, Rusia, Bielorrusia) = Viber + Telegram.** Telegram es enorme y además es la opción "privacy-first" en toda Europa.
- **Telegram es gratis a nivel API** (mensajes ilimitados, sin costo por mensaje), lo que lo hace ideal como canal de bajo costo y como hedge contra cambios de política de Meta (que en 2026 ya baneó bots generalistas rivales en WhatsApp).
- **Viber tiene costo fijo alto** (€100-115/mes por bot + €0,01-0,02 por mensaje iniciado por el bot en los Balcanes), pero las **sesiones iniciadas por el usuario son gratis e ilimitadas**. Esto casa perfecto con el modelo de Tero: el usuario escribe primero (gratis), y los avisos proactivos (recordatorios) son los que se cobran.

### 3.3 Tamaño de mercado y competencia

- Mercado de asistentes personales por chat en plena explosión (Meta Muse, OpenAI dots, Grok Bot, Claude, Manus, Notis, Folk, Martin, etc.), pero **la mayoría no está disponible en Europa** (Meta Muse solo EE.UU./Canadá; dots y Gemini excluyen EEE/UK/CH; Grok corre en EE.UU.).
- **Notis** (notis.ai) es el competidor más cercano al concepto de Tero: vive en WhatsApp/Telegram/iMessage/Slack/email, ejecución profunda, $20-$149/mes. Pero es "AI intern" para trabajo, no agenda familiar compartida.
- **Ventana de oportunidad real**: en Europa hay demanda de asistentes personales pero poca oferta disponible por GDPR; Tero puede posicionarse como "el asistente de agenda familiar por chat, GDPR-friendly, multi-canal".

---

## 4. Viabilidad técnica y económica

### 4.1 Costos por canal (por usuario activo/mes)

| Canal | Costo fijo | Costo por mensaje | Notas |
|---|---|---|---|
| **WhatsApp (Meta Cloud API)** | $0 (sin fee de API) | ~$0,03-0,06 utility en Europa; marketing $0,08-0,14; **service replies gratis los primeros 1.000/mes por número** | Desde julio 2025 se cobra por mensaje entregado. Los mensajes que el usuario envía son gratis. |
| **Viber (bot)** | **€100-115/mes por bot** (más €300 de depósito de garantía + €70 registro + €9,99 validación) | Sesiones iniciadas por usuario: **gratis e ilimitadas**. Mensajes iniciados por el bot: €0,01-0,02 en Balcanes | Mínimo €100-150/mes por sender activo. Un solo bot sirve a todos los usuarios. |
| **Telegram (Bot API)** | **$0** | **$0** (mensajes ilimitados) | Solo se paga el LLM (Claude/OpenAI) y la infra. Telegram no cobra nada por bots. |

**Conclusión económica**: un bot de Telegram es casi costo marginal cero. Un bot de Viber tiene un piso de ~€100/mes (asumible con pocos usuarios pagos). WhatsApp es el más caro por mensaje proactivo, pero tiene el mayor alcance en Europa Occidental. La estrategia óptima es **un solo backend con capa de canal intercambiable**, y enrutar cada usuario por su canal preferido.

### 4.2 Costo por usuario activo (estimación)

Asumiendo un usuario Tero+ que recibe ~60 mensajes de Tero/mes (buen día + 1/hora antes de cada evento + resúmenes):

- **WhatsApp**: ~$2-4/mes en Meta fees (utility) → margen ajustado al precio de €9,99.
- **Viber**: €0 (sesiones gratuitas si el usuario responde) + ~€1 si el bot inicia recordatorios fuera de sesión → margen bueno.
- **Telegram**: ~$0 → margen excelente.

Por eso conviene: **en Balcanes, Viber como canal principal (costo bajo por sesión); en Europa Occidental, WhatsApp pero optimizando (batch de recordatorios, usar la PWA para avisos gratis como ya hace Tero en el plan gratis).**

### 4.3 Cumplimiento legal (GDPR / EU AI Act / pagos)

Puntos que hay que resolver antes de lanzar en UE:

1. **GDPR**:
   - Base jurídica: consentimiento expreso + contrato (los términos por WhatsApp ya son una forma de aceptación; hay que añadir consentimiento explícito para transferencias a EE.UU.).
   - **Transferencias internacionales**: Anthropic, OpenAI, Supabase y Vercel están en EE.UU. Necesitan Cláusulas Contractuales Tipo (SCC) o proveedores con región UE. Supabase y Vercel permiten región UE; Anthropic/OpenAI tienen opciones de residencia de datos (Zero Data Retention / EU processing). Hay que migrar o configurar.
   - Derechos ARCO (acceso, rectificación, supresión, portabilidad, oposición) + borrado en 30 días + copias de seguridad cifradas hasta 30 días (ya lo hace Tero, bien).
   - Minimización: los audios ya se descartan (bien). Hay que documentar retención por categoría.
   - DPO (Data Protection Officer) si se procesan datos sensibles a gran escala (salud/remedios) — Tero trata datos de salud (remedios, turnos), lo que es **dato sensible** bajo GDPR Art. 9. Conviene tener DPO y consentimiento explícito para salud.
   - Privacy by design: cifrado en tránsito y en reposo (ya), acceso restringido (ya).
2. **EU AI Act**:
   - Obligaciones para proveedores de modelos de IA de propósito general desde agosto 2025 (aplican a Anthropic/OpenAI, no directamente a Tero, pero Tero debe ser transparente: **decir que es IA**, no engañar).
   - Tero ya es transparente ("Tero es un asistente con IA"). Hay que añadir un aviso claro en el primer mensaje y en la web.
   - Un asistente de agenda **no es sistema de alto riesgo** (no es salud crítica ni scoring crediticio), pero los recordatorios de medicación tocan salud: hay que disclaimer fuerte ("no es servicio médico", ya lo tiene en términos argentinos; adaptar a UE, emergencias 112).
3. **Pagos**:
   - Mercado Pago no opera en UE. Hay que integrar **Stripe** (tarjeta, SEPA Direct Debit, iDEAL, etc.) o PayPal.
   - Derecho de desistimiento de 14 días en UE (vs. 10 días en Argentina) → ajustar términos.
   - IVA por país (OSS/One-Stop-Shop) y facturación.
4. **Consumer protection / términos**:
   - Los términos actuales son "borrador en revisión" (asistidos por IA, sin abogado). **Para Europa hay que tener términos revisados por abogado local** (al menos EN + idiomas locales).
   - Jurisdicción: Argentina hoy. Para UE conviene entidad europea o al menos términos bajo ley del país de operación.
5. **Numeración de emergencias**: 112 en UE (vs. 911/107 en Argentina). Adaptar.

### 4.4 Localización

- Idiomas prioritarios: **inglés** (base), **serbio** (latinica + cirílica), **búlgaro**, **griego**, **español** (España/LatAm), **ucraniano**, **ruso** (opcional, cuidado con sanciones).
- El tono de Tero es muy argentino ("vos", "che", "un caño"). Hay que **re-escribir el copy por mercado**, no traducir literal. El estilo "amigo que se acuerda" funciona, pero el lunfardo no.
- Zonas horarias, formatos de fecha (DD/MM en Europa), moneda (€), teléfonos (+381, +359, +30, +34, etc.).

---

## 5. Funciones "cool" a añadir (priorizadas)

### Tier 1 — Alto impacto, bajo esfuerzo (hacer primero)

1. **Capa de canal multi-mensajería** (WhatsApp + Viber + Telegram) con identidad unificada por número/usuario. Sin esto no hay expansión.
2. **Viber rich messages**: teclados inline, carruseles, botones "Listo / En 15 min" (ya existen en WhatsApp), stickers.
3. **Telegram Mini App** para el panel "Mi semana" (en vez de abrir navegador) + comandos `/today`, `/add`, `/nidos`.
4. **Pricing por región** con Stripe + SEPA; tiers: Free / Pro (€4,99 Balcanes / €7,99 Europa) / Family (€9,99).
5. **Multi-idioma** del bot y de la web (i18n).
6. **Exportación de datos** (GDPR portabilidad) en JSON/ICS.
7. **Calendario bidireccional**: Google Calendar (ya planeado) + Outlook/Microsoft 365 + Apple Calendar (CalDAV) + ICS import/export.
8. **Sincronización de contactos/familia**: invitar por link funciona igual en todos los canales.

### Tier 2 — Diferenciadores fuertes

9. **Tiempo de viaje / "salí antes"**: integración con Google Maps/OSM para avisar con margen de traslado (muy valorado en ciudades europeas).
10. **Clima en el resumen** ya existe (Open-Meteo); añadir alertas de lluvia para eventos al aire libre.
11. **Hábitos y streaks**: seguimiento de rutinas (ejercicio, agua, medicación) con rachas y recordatorios adaptativos.
12. **Listas inteligentes**: foto de la heladera → lista de compras; ticket → gastos.
13. **Cumpleaños y regalos**: recordatorio con ideas de regalo y link de compra (afiliados).
14. **Asignación de tareas en nidos**: "quién busca a los chicos" con rotación automática.
15. **Encuestas/polls en nidos** (¿quién trae qué al asado?) — nativo en Telegram/Viber.
16. **Recordatorios basados en ubicación** (geofencing): "cuando llegues a casa, recordame X".
17. **Integración con email**: reenviar un mail o invitación de calendario → Tero lo agenda (ya mencionado en términos; reforzar con parser de .ics).
18. **Modo "no molestar"** y horarios de silencio por usuario (GDPR/privacidad + UX).
19. **Resumen semanal para nidos** (ya existe el domingo 18h para grupo) → extender a todos.
20. **Voz de salida (TTS)**: Tero responde con audio en el idioma del usuario (muy "cool" y accesible).

### Tier 3 — Apuestas a futuro

21. **Agente proactivo con memoria a largo plazo** (preferencias, relaciones, rutinas aprendidas) — como Notis/Folk pero enfocado en agenda familiar.
22. **Integración con escuelas** (e-dnevnik, iDoceo, etc.) para importar calendario escolar automáticamente.
23. **Gestión de gastos compartidos** en nidos (quién pagó qué, división).
24. **Salud y bienestar**: adherencia a medicación con confirmación, recordatorios de vacunas pediátricas por país (calendario nacional), telemedicina links.
25. **Smart home / IoT**: "cuando salga de casa, apagá las luces" (via Home Assistant).
26. **Modo offline/SMS fallback** para zonas con mala conectividad (Balcanes rurales).
27. **Gamificación familiar**: puntos por completar tareas, tablero semanal.
28. **Marketplace de "nidos" públicos** (grupos de barrio, clubes) con moderación.
29. **API pública / webhooks** para integraciones (Zapier, Make, n8n).
30. **White-label** para agencias/clínicas/escuelas (B2B2C).

---

## 6. Riesgos y desafíos

| Riesgo | Impacto | Mitigación |
|---|---|---|
| **Meta banea bots generalistas en WhatsApp** (ya ocurrió en 2026 con rivales) | Alto | Diversificar canales (Viber, Telegram) desde el día 1; no depender solo de WhatsApp |
| **Costo por mensaje de WhatsApp** erosiona margen | Medio | Usar PWA/app para avisos gratis (como ya hace Tero en plan gratis); batch de recordatorios; priorizar Viber/Telegram donde convenga |
| **GDPR / datos de salud** | Alto | DPO, SCC, región UE para DB, consentimiento explícito para salud, términos revisados por abogado |
| **EU AI Act** (transparencia IA) | Medio | Aviso claro de IA en primer mensaje y web; disclaimer médico adaptado (112) |
| **Viber costo fijo €100/mes por bot** | Bajo | Asumible; un solo bot para todos; primer mes commitment-free |
| **Precio inaccesible en Balcanes** | Medio | Tier regional €4,99; prueba gratis 3 días sin tope (ya existe) |
| **Localización y soporte** | Medio | Comunidad/moderadores locales; docs en idioma local |
| **Competencia (Notis, Meta Muse si entra a UE)** | Medio | Diferenciador: agenda familiar compartida + audio-first + sin app + privacidad |
| **Pagos (Mercado Pago no opera en UE)** | Alto | Migrar a Stripe + SEPA antes de lanzar |
| **Términos "borrador"** | Alto | Revisión legal local antes de operar en UE |

---

## 7. Roadmap sugerido

### Fase 0 — Preparación (4-6 semanas)
- Revisión legal: términos + privacidad en EN + idiomas locales (serbio, búlgaro, griego), GDPR, EU AI Act, 14 días de desistimiento, 112.
- Migrar infra a región UE (Supabase EU, Vercel EU) y configurar SCC/DPA con Anthropic y OpenAI (o ZDR/EU processing).
- Integrar Stripe + SEPA; definir precios por región.
- i18n del bot y la web.

### Fase 1 — Lanzamiento Balcanes (Viber-first) (6-8 semanas)
- Implementar canal Viber (bot + rich messages).
- Lanzar en Serbia, Bulgaria, Grecia, Macedonia del Norte, Bosnia, Montenegro.
- Idiomas: serbio, búlgaro, griego, inglés.
- Pricing: Free / Pro €4,99 / Family €9,99.
- Marketing vía Viber communities, influencers locales, grupos de padres.

### Fase 2 — Europa Occidental (WhatsApp) (4-6 semanas)
- Optimizar costos de WhatsApp (PWA para avisos gratis, batch).
- Idiomas: español (ES), inglés, alemán, francés, italiano.
- Pricing: Free / Pro €7,99 / Family €12,99.

### Fase 3 — Telegram + funciones cool (6-8 semanas)
- Canal Telegram (bot + Mini App para panel).
- Tier 1 features: calendario bidireccional (Outlook/Apple), exportación GDPR, multi-idioma completo.
- Tier 2: tiempo de viaje, hábitos/streaks, listas inteligentes, TTS.

### Fase 4 — Expansión y B2B (continuo)
- Tier 3 features, white-label, API pública, integración con escuelas.

---

## 8. Conclusión

Tero no es "otra app de recordatorios": es un **cambio de paradigma** (la agenda vive en el chat, se gestiona por audio, se comparte por nidos, sin fricción de instalación). Ese paradigma **funciona en cualquier cultura** donde la gente ya vive en el chat — y los Balcanes y Europa lo hacen más que nadie (WhatsApp ~80% de europeos; Viber ~90% en los Balcanes).

**Vale la pena adaptarlo**, con tres condiciones innegociables:

1. **Multi-canal desde el inicio** (Viber para Balcanes, WhatsApp para Europa Occidental, Telegram como hedge y para el Este). Sin esto se pierde el 90% de los Balcanes.
2. **Cumplimiento GDPR + EU AI Act + pagos en euros** antes de tocar un solo usuario europeo. Los datos de salud (remedios) obligan a ser escrupulosos.
3. **Precio localizado** (€4,99 en Balcanes, no €14,99) y copy re-escrito por mercado, no traducido.

Si se ejecuta así, los Balcanes son un **mercado ganable con poca competencia** (los grandes asistentes de IA aún no están disponibles en la UE) y Europa Occidental una **segunda ola natural**. El concepto de "nidos" (agenda compartida familiar) es especialmente fuerte en culturas familiares como las balcánicas y mediterráneas.

**Recomendación final: GO — pero como producto multi-canal y compliance-first, no como port directo.**

---

## 9. Fuentes

- Sitio completo de Tero: https://heytero.app/ y subpáginas (/, /proyecto/, /notas/*, /panel/, /app, /terminos/, /privacidad/, /arrepentimiento/, /reportar/, /sitemap.xml).
- Viber — Wikipedia (penetración por país, mercado balcánico).
- Infobip — "Most popular messaging apps by country" (2026).
- Sinch — "The most popular messaging apps in the world by country" (nov 2025).
- World Population Review — Viber users by country (2026).
- SMSBAT / Chatbotscape / Respond.io / Viber Help — modelo comercial de bots de Viber (€100-115/mes, sesiones gratis).
- Meta Developers / Swarmhit / Calypso — pricing de WhatsApp Business API (julio 2025, por mensaje).
- Optimum-Web / Synapse Team / Botract — pricing de Telegram Bot API (gratis).
- Fin.ai / DevRox / Sonomos / ThinkAIWorks — GDPR y EU AI Act para chatbots (2025-2026).
- CatDoes / Notis.ai / TechCrunch / WeTheFlywheel — panorama de asistentes personales por chat en 2026.
- Dave Keating (Substack) — "Europe has a WhatsApp problem".

---

*Investigación realizada navegando el sitio completo con Playwright y consultando fuentes públicas. Los números de usuarios de Tero en la home se renderizan en cliente y no se capturaron en el snapshot estático; se citan tal como aparecen en el sitio.*
