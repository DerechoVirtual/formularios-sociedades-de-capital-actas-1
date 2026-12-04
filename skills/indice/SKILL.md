---
name: indice
description: "Índice de los 35 formularios de Sociedades de capital: constitución, capital, administradores y cuentas — Actas, estatutos y escrituras I. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Sociedades de capital: constitución, capital, administradores y cuentas — Actas, estatutos y escrituras I: índice de formularios

> Plugin `formularios-sociedades-de-capital-actas-1` · 35 formularios · normativa revisada el 25-11-2026.

## Qué es

Para el día a día societario de las SL y SA fuera de las juntas: constitución y estatutos, nombramiento, cese y renuncia de administradores, poderes, aumentos y reducciones de capital, transmisión de participaciones y acciones, cuentas anuales y auditor, disolución y liquidación, y los escritos al Registro Mercantil. Las juntas y actas están en `formularios-juntas-y-actas-de-sociedades`.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-sociedades-de-capital-actas-1:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-sociedades-de-capital`: Demandas y solicitudes, Contestaciones y oposiciones, Escritos de trámite y Comunicaciones y cartas
- `formularios-sociedades-de-capital-actas-2`: Actas, estatutos y escrituras II
- `formularios-sociedades-de-capital-contratos`: Contratos y pactos

### Estatutos, actas, certificaciones y escrituras (35)

| Código | Formulario | Skill |
|---|---|---|
| MER-0039 | Escritura pública de aumento de capital de una SL | `escritura-publica-aumento-capital-sl-mer-0039` |
| MER-0041 | Escritura pública de aumento de capital de una SA | `escritura-publica-aumento-capital-sa-mer-0041` |
| MER-0068 | Anuncio de la reducción de capital de una SL para que los acreedores ejerzan su derecho de oposición | `anuncio-reduccion-capital-sl-acreedores-ejerzan-mer-0068` |
| MER-0069 | Anuncio en el BORME de un acuerdo de SL que da derecho de separación | `anuncio-borme-acuerdo-sl-da-derecho-separacion-mer-0069` |
| MER-0088 | Anuncio en prensa del acuerdo de reducción del capital de una SA | `anuncio-prensa-acuerdo-reduccion-capital-sa-mer-0088` |
| MER-0095 | Anuncio de oferta de nuevas participaciones de SL para el ejercicio del derecho de preferencia | `anuncio-oferta-nuevas-participaciones-sl-ejercicio-mer-0095` |
| MER-0121 | Anuncio en el BORME de la reclamación de desembolsos pendientes a los accionistas | `anuncio-borme-reclamacion-desembolsos-pendientes-mer-0121` |
| MER-0155 | Anuncio del acuerdo de reducción del capital de una SA | `anuncio-acuerdo-reduccion-capital-sa-mer-0155` |
| MER-0158 | Anuncio de reducción y aumento simultáneo de capital de SA con derecho de suscripción | `anuncio-reduccion-aumento-simultaneo-capital-sa-mer-0158` |
| MER-0162 | Anuncio de oferta de retirada de acciones de asignación gratuita en la ampliación de capital de SA | `anuncio-oferta-retirada-acciones-asignacion-gratuita-mer-0162` |
| MER-0183 | Escritura de constitución de una sociedad anónima deportiva | `escritura-constitucion-sociedad-anonima-deportiva-mer-0183` |
| MER-0186 | Escritura pública de creación o extinción de prestaciones accesorias en una SL | `escritura-publica-creacion-extincion-prestaciones-mer-0186` |
| MER-0195 | Escritura pública de compraventa de acciones al portador de una SA | `escritura-publica-compraventa-acciones-portador-sa-mer-0195` |
| MER-0196 | Escritura pública de compraventa de acciones nominativas de una SA | `escritura-publica-compraventa-acciones-nominativas-sa-mer-0196` |
| MER-0198 | Escritura notarial de otorgamiento de poder | `escritura-notarial-otorgamiento-poder-mer-0198` |
| MER-0208 | Escritura pública de liquidación de una sociedad anónima | `escritura-publica-liquidacion-sociedad-anonima-mer-0208` |
| MER-0209 | Escritura pública de cese y nombramiento de administradores de una sociedad anónima | `escritura-publica-cese-nombramiento-administradores-mer-0209` |
| MER-0215 | Escritura pública de creación o extinción anticipada de prestaciones accesorias en una SA | `escritura-publica-creacion-extincion-anticipada-mer-0215` |
| MER-0220 | Escritura pública de donación de acciones nominativas de una SA a un descendiente | `escritura-publica-donacion-acciones-nominativas-sa-mer-0220` |
| MER-0223 | Escritura de constitución de una SA con aportaciones dinerarias y no dinerarias | `escritura-constitucion-sa-aportaciones-dinerarias-no-mer-0223` |
| MER-0230 | Escritura de constitución de una SL con aportaciones dinerarias, no dinerarias o mixtas | `escritura-constitucion-sl-aportaciones-dinerarias-no-mer-0230` |
| MER-0231 | Escritura de unipersonalidad sobrevenida de una SL por adquirir un socio todas las participaciones | `escritura-unipersonalidad-sobrevenida-sl-adquirir-mer-0231` |
| MER-0236 | Escritura de apoderamiento mercantil otorgada por una sociedad anónima a favor de un tercero | `escritura-apoderamiento-mercantil-otorgada-sociedad-mer-0236` |
| MER-0237 | Escritura pública de donación de participaciones de una SL a un descendiente | `escritura-publica-donacion-participaciones-sl-mer-0237` |
| MER-0238 | Escritura pública de cese y nombramiento de administradores de una sociedad limitada | `escritura-publica-cese-nombramiento-administradores-mer-0238` |
| MER-0247 | Escritura pública de liquidación de una sociedad limitada | `escritura-publica-liquidacion-sociedad-limitada-mer-0247` |
| MER-0251 | Escritura pública de disolución y liquidación simultáneas de una sociedad limitada | `escritura-publica-disolucion-liquidacion-simultaneas-mer-0251` |
| MER-0256 | Escritura pública de cambio de socio único en una sociedad limitada unipersonal | `escritura-publica-cambio-socio-unico-sociedad-limitada-mer-0256` |
| MER-0259 | Escritura de constitución de una sociedad unipersonal, limitada o anónima | `escritura-constitucion-sociedad-unipersonal-limitada-mer-0259` |
| MER-0260 | Escritura pública de cambio de socio único en una sociedad anónima unipersonal | `escritura-publica-cambio-socio-unico-sociedad-anonima-mer-0260` |
| MER-0262 | Escritura de unipersonalidad sobrevenida de una SA por pasar todas las acciones a un solo socio | `escritura-unipersonalidad-sobrevenida-sa-pasar-todas-mer-0262` |
| MER-0300 | Escritura pública de disolución y liquidación simultáneas de una sociedad anónima | `escritura-publica-disolucion-liquidacion-simultaneas-mer-0300` |
| MER-0304 | Escritura de constitución de sociedad con aportación de un bien ganancial | `escritura-constitucion-sociedad-aportacion-bien-mer-0304` |
| MER-0305 | Escritura de ampliación de capital con aportación de un bien ganancial | `escritura-ampliacion-capital-aportacion-bien-ganancial-mer-0305` |
| MER-0308 | Escritura de revocación de poder mercantil | `escritura-revocacion-poder-mercantil-mer-0308` |
