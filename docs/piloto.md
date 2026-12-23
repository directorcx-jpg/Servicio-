# Piloto en producción — CRM CETA

> Inicio: 2026-07-24 · Este documento ES la bitácora del piloto: cada
> hallazgo de los asesores se registra aquí, se prioriza y se marca cuando
> queda corregido y desplegado. Los ajustes puntuales de un archivo van
> directo; lo que implique cambio de flujo o esquema pasa por el ciclo de
> skills.

## Estado del arranque
- [x] Datos de prueba eliminados de la base (gestiones, clientes, vehículos,
  cotizaciones) — los usuarios, asesores de taller, sedes y webhooks se
  conservan.
- [x] Versión desplegada al iniciar: 1.18.0.
- [ ] Todos los asesores hicieron Ctrl+F5 y entraron con su cuenta.

## Cómo reportar (para el equipo)
Cada hallazgo con: **quién** lo encontró, **qué pasó** (pasos), **qué
esperaba**, y pantallazo si aplica. Pablo los trae a esta bitácora.

## Hallazgos

| # | Fecha | Reportó | Hallazgo | Prioridad | Estado |
|---|-------|---------|----------|-----------|--------|
| 1 | 2026-07-24 | Pablo | Descuento del cotizador no cuadra con la base oculta del Excel: la columna MO del libro trae $142.800 fijos ($120.000+IVA) que no se descuentan | Alta | ✅ Corregido |
| 2 | 2026-07-24 | Pablo | Buscador global no sugiere clientes al buscar por PLACA (por teléfono sí) | Alta | ✅ Corregido |
| 3 | 2026-07-24 | Pablo | Falta resultado "Gestión de compañero" (contacto ya realizado por otro asesor) | Media | ✅ Corregido |
| 4 | 2026-07-24 | Pablo | We Go se agendan a ciegas: falta vista por día/ciudad/franja y aviso de doble agendamiento | Alta | ✅ Corregido |
| 5 | 2026-07-24 | Pablo | Franjas horarias no corresponden a la operación (deben ser 7:10 → 17:50 cada 20 min) | Media | ✅ Corregido |
| 6 | 2026-07-24 | Pablo | Falta opción "Otros" en grupo de chat origen al radicar | Baja | ✅ Corregido |
| 7 | 2026-07-29 | Pablo | Nota Quiter/Evolution desordenada para el asesor de taller: debe iniciar con motivo + tipo de mantenimiento + costo, y sin signos (++, ??, *) | Alta | ✅ Corregido |
| 8 | 2026-07-29 | Pablo | El histórico de seguimientos (Google Sheet) no está en la plataforma: al buscar por placa/teléfono no se ve si otro asesor ya gestionó el caso (regla de 20 días) | Alta | ✅ Importado |
| 9 | 2026-07-31 | Pablo | Control de Gestión sin filtro por fecha de radicación: no se puede auditar lo radicado por rango con cifras completas | Media | ✅ Corregido |
| 10 | 2026-08-01 | Pablo | El filtro de fechas consultaba al instante al cambiar cada campo; debe ejecutarse con un botón "Aplicar" | Baja | ✅ Corregido |
| 11 | 2026-08-01 | Pablo | Las notificaciones de Google Chat de un caso nuevo caían en el hilo viejo de la misma placa (hilo por placa) | Alta | ✅ Corregido |
| 12 | 2026-08-01 | Pablo | El usuario de prueba "Servicio al Cliente" participaba en la rotación de casos internos en producción | Alta | ✅ Corregido |
| 13 | 2026-08-01 | Pablo | Radicar un caso de un cliente existente obliga a re-digitar todos sus datos (tiempo perdido y riesgo de duplicar por teléfono mal escrito) | Media | ✅ Corregido |
| 14 | 2026-08-03 | Pablo | "Gestión de compañero" exige observación pero el campo no aparece en pantalla (vivía dentro de la sección de cita, oculta para ese resultado) — no se podía guardar | Alta | ✅ Corregido |
| 15 | 2026-08-04 | Pablo | Directorio telefónico Armotor y lista VIP desactualizados/mal transcritos en la plataforma | Media | ✅ Actualizado |
| 16 | 2026-08-06 | Pablo | Modo TV congelado (refrescaba desde la caché local, no de la base), con pantalla completa forzada (no deja proyectar 3 herramientas) y sin filtros ni paneles configurables | Alta | ✅ Corregido |
| 17 | 2026-08-12 | Pablo | El descuento del cotizador no cuadra con el Excel: el libro cambió su fórmula (descuenta la MO por horas del kit + alineación, sin porción fija) y faltaban los % de 5 en 5 | Alta | ✅ Corregido |
| 18 | 2026-08-14 | Pablo | We Go de QLZ834 invisible en el front: quedó agendado al 19/07 (mes anterior elegido por error) y las vistas solo muestran fechas futuras; el panel permitía guardar fechas pasadas | Media | ✅ Corregido |
| 19 | 2026-08-14 | Pablo | La notificación de chat al agendar no incluía la fecha/hora de la cita ni los datos del We Go (llegaba solo el estado, dentro del hilo del caso, fácil de no ver) | Media | ✅ Corregido |
| 20 | 2026-08-14 | Pablo | We Go sin visibilidad propia: el aviso quedaba enterrado en el hilo del caso, no había recordatorio la víspera, y el Control no mostraba dirección ni teléfono de la recogida | Alta | ✅ Corregido |
| 21 | 2026-08-17 | Pablo | Faltaba ver a cuántos días del mes se está agendando (TV); direcciones de Cartago y La Dorada desactualizadas; el libro del cotizador cambió precios (432 kits) y el seed del CRM quedó viejo | Alta | ✅ Corregido |
| 22 | 2026-08-20 | Pablo | Gestionar un registro importado (NXM893) sobrescribía la fila de julio: la gestión de hoy quedaba invisible en Control (radicación vieja) | Alta | ✅ Corregido |
| 23 | 2026-08-21 | Pablo | Placas mal digitadas crean vehículos fantasma: el cliente queda con dos placas y doble registro (casos NZY904→NXO081 y MXM930→NXM930) | Alta | ✅ Corregido |
| 24 | 2026-08-21 | Pablo | Seguimientos programados que quedan vivos aunque el cliente terminó agendado en una gestión posterior (caso LUT225): la cola acumula llamadas ya innecesarias | Media | ✅ Corregido |
| 25 | 2026-08-21 | Pablo | Registros desorganizados: guardar con datos parciales (solo placa) desvinculaba el cliente del vehículo y borraba datos conocidos (LUT225 quedó "Sin cliente asociado") | Alta | ✅ Corregido |
| 26 | 2026-08-21 | Pablo | Leads Meta (hojas KIA y Honda) quedaban en Drive sin gestionar: transcripción manual y contactos fuera de la meta de 2 horas | Alta | ✅ En producción |
| 27 | 2026-08-21 | Pablo | Cada actualización de precios del libro exigía re-sincronizar el CRM a mano (seed viejo, horas estáticas, Apps Script lento → caché desactualizada) | Alta | ✅ Corregido |
| 28 | 2026-08-21 | Pablo | Los leads Meta entraban como origen "Interno": no se distinguían en Control ni se podía medir su efectividad | Media | ✅ Corregido |
| 29 | 2026-08-21 | Pablo | La matriz de agendas del TV mostraba todo el mes por fecha de cita, no para qué días quedó agendado lo radicado en el rango | Media | ✅ Corregido |
| 30 | 2026-08-21 | Pablo | La tarjeta de cotización descargable no tenía la identidad Armotor (colores, tipografía, logo, TyC) | Baja | ✅ Corregido |
| 31 | 2026-08-29 | Pablo | Cotizador sin modelos para Juan Manuel (Johana sí veía): la hoja "Kits Kia" del libro quedó con 464 filas ocultas y el corte de las 9 pm borró 434 kits de Supabase | Alta | ✅ Corregido |
| 32 | 2026-08-31 | Pablo | Vehículos agendados que no ingresan al taller: la alerta por correo al asesor de servicio no genera la llamada de reagendamiento (IT no comparte el sheet de entradas) | Alta | ✅ En producción |
| 33 | 2026-08-31 | Pablo | Al gestionar un no-ingreso no había forma de tipificar la reagenda: tocaba usar "Agendado" y no se distinguía cita nueva de cita recuperada | Media | ✅ Corregido |
| 34 | 2026-09-01 | Pablo | We Go marcado con la tipificación Reagenda no notificaba: el hilo de chat y el recordatorio diario solo reconocían "Agendado" | Alta | ✅ Corregido |
| 35 | 2026-09-04 | Pablo | La rotación seguía asignando casos a asesores inactivados (Mille, Juan Diego): los bloques ya armados no validaban contra los activos; y el coordinador no tenía forma de controlar quién está operativo | Alta | ✅ Corregido |

## Corregidos y desplegados
- **#1 Descuento del cotizador** (v1.18.1): la fórmula ahora descuenta solo
  la base descontable (MO − $142.800 fijos). Validado al peso contra dos
  casos de la base oculta: SOLUTO 30% → $856.182 y PICANTO 20% → $862.221.
  La porción fija quedó configurable en `data.js` (`moFijaNoDescontable`).
- **#2 Búsqueda por placa en el buscador global** (v1.18.2): la guarda
  anti-carrera comparaba el input (mayúsculas) contra el término en
  minúsculas y descartaba toda sugerencia con letras; los teléfonos (solo
  dígitos) sí pasaban. Comparación ahora en minúsculas por ambos lados.
  Verificado con la placa GXT151 (existente en la base).
- **#3–#6 Paquete de mejoras** (v1.19.0, spec
  2026-07-24-mejoras-piloto-gestion-companero-wego-franjas): resultado
  "Gestión de compañero" como categoría propia del enum (mínimo: nombre +
  placa + observación obligatoria, exento de km; Evolution: CONTACTO ·
  GESTIONADO POR COMPAÑERO); sección "We Go agendados" en Control Gestión
  + advertencia en vivo no bloqueante al agendar franja ocupada; franjas
  7:10 → 17:50 cada 20 min en todos los campos de hora; grupo "Otros" al
  radicar (sin alerta de chat, por diseño).
- **#7 Nota Quiter/Evolution reordenada** (v1.19.1): la nota ahora abre con
  `MOTIVO + KM + VALOR IVA INCLUIDO`, sigue la novedad del cliente, luego
  las validaciones (`VALIDAR ADICIONALES // VALIDAR ACCESORIOS // ...`),
  placa y teléfono al final, y cierra con `// CALL CENTER /INICIALES`.
  Se retiraron los signos ++, ?? y * (solo queda //). Aplica a todos los
  resultados, incluida la nueva "Gestión de compañero".
- **#8 Importación del histórico de seguimientos** (2026-07-31, solo datos,
  sin cambio de código). El primer intento (2026-07-30) cargó 111 filas de
  abril porque el export de Drive truncaba la hoja; se revirtió completo y
  se rehizo desde el Excel descargado íntegro (la hoja real tiene 3.823
  filas). Quedaron los **1.263 registros del 01/07 al 30/07 de 2026**
  (1.152 agendados + 111 en seguimiento), con 1.135 clientes (nombre
  provisional `CLIENTE <placa>`) y 1.140 vehículos. Cada gestión conserva
  su fecha real (`creado_en`) y su dueño mapeado por EJECUTIVO → usuario
  (Mille Johana 280, Héctor Alejandro 304, Karen Julieth 254, Juan Manuel
  236, Juan Diego 189). **Solo consulta:** todos van con
  `fecha_seguimiento = null`, así que ninguno entra a la cola de
  seguimientos ni genera pendientes; la fecha de próxima llamada del
  Excel quedó como texto en la observación. Etiquetados
  `tipo_radicacion = 'Importado'` para identificarlos o revertirlos.
  Migración asociada: `gestiones_sede_nullable_historico` (filas
  históricas sin ciudad).
- **#9 Filtro por fecha de radicación en Control de Gestión** (v1.20.0,
  spec 2026-07-31-filtro-fecha-radicacion-control-gestion): selector
  desde/hasta que consulta el rango directo a Supabase (no a la caché con
  tope); contadores, balance por asesor, tabla y gráficas reflejan todo lo
  radicado en el rango; columna "Radicado" (fecha y hora) visible; por
  defecto últimos 7 días; tope de seguridad 2.000 con aviso; rango
  invertido se corrige solo.
- **#10 Botón "Aplicar" en el filtro de fechas** (v1.20.1): cambiar las
  fechas ya no consulta al instante; el rango se ejecuta al pulsar Aplicar.
- **#11 Hilo de Google Chat por caso** (migración
  `chat_thread_por_gestion`, solo base de datos): el hilo de las
  notificaciones era por placa, así que un caso nuevo de una placa
  respondía en el hilo del caso viejo. Ahora cada gestión abre su propio
  hilo y sus actualizaciones sí quedan encadenadas en él.
- **#12 Usuario de prueba fuera de la rotación** (solo datos): "Servicio
  al Cliente" (servicioalcliente@armotor.com) quedó `activo = false` — no
  recibe casos de la rotación ni puede iniciar sesión. Nunca alcanzó a
  tener casos asignados. Si se necesita esa cuenta activa sin rotación,
  la opción es cambiarle el rol a `asesor_digital`.
- **#13 Autocompletado por placa al radicar** (v1.21.0, spec
  2026-08-01-autocompletar-radicacion-por-placa): al salir del campo placa
  en "Radicar caso interno", la plataforma busca la ficha y llena solo los
  campos vacíos (nombre, teléfono, ciudad) con aviso "Datos traídos de la
  ficha"; si la placa no existe o falla la búsqueda, todo sigue manual.
- **#14 Observación visible en Gestión de compañero** (v1.22.0): el campo
  Observación salió de la sección "Adicionales y cierre" (que se oculta en
  ese resultado) a su propio bloque, visible en Agendado y en Gestión de
  compañero. Verificado: sin observación el semáforo pide el campo (ahora
  visible); con ella marca "Listo para guardar".
- **#15 Directorio Armotor y VIP actualizados** (v1.23.0, migración
  `contenido_tipo_directorio`): 74 contactos del Excel "Directorio
  Telefónico Armotor" cargados como tipo `directorio` del contenido
  editable, organizados por sede (Regional, Manizales, Pereira, Armenia,
  Cartago, La Dorada) y visibles en "Contactos y Sedes" → sección
  "Directorio Armotor por sede" (buscable). Lista VIP reemplazada por los
  18 clientes validados de los Sheets (nombres y placas corregidos, placas
  correlacionadas por cliente, teléfonos secundarios y notas de
  verificación); pendientes marcados en la nota de cada entrada (tel de
  Claudia Yepes, placas por confirmar de Jorge Mejía y Susana Trujillo,
  posible duplicado Rafael Mejía = CLIENTE GTQ194). Ambos tipos editables
  desde "Editar contenido".
- **#16 Modo TV dinámico** (v1.24.0, spec 2026-08-06-modo-tv-dinamico):
  el botón Modo TV ahora abre una ventana propia dimensionable (para
  proyectar junto a Evolution y Chatwoot), consulta Supabase cada 30 s con
  el rango y filtros del Control de Gestión, y muestra los paneles
  elegidos con el botón "Paneles TV" (selección recordada): agendas por
  ciudad, gestión por asesor, servicio agendado por asesor, y pendientes/
  no contesta, más los contadores grandes. Si el navegador bloquea la
  ventana emergente o se cierra la pestaña del CRM, avisa qué hacer.
- **#17 Descuento del cotizador alineado al Excel vigente** (v1.25.0):
  se leyeron las fórmulas del libro "5-Cotizador Manual Mayo Posventa
  Ceta" (Drive): el descuento aplica sobre la MO POR HORAS del kit + la
  alineación del modelo (0,6 h), a $219.000/h × IVA — la regla anterior de
  la porción fija de $142.800 (hallazgo #1) quedó obsoleta porque el libro
  cambió. Las horas por kit (419 kits, 41 modelos) se extrajeron del mismo
  libro a `cotizador-horas-seed.js`; si un kit no está en la tabla, cae a
  la MO de precios + alineación. Validado al peso con el caso SONET (QY)
  agrupado al 10%: $673.435 igual que el Excel. Descuentos ahora de 5 en 5
  hasta 50%.
- **#18 We Go con fecha en el pasado** (v1.25.1): la gestión de QLZ834
  (Mille, 14/08) quedó con cita y We Go al 19/07 (mes anterior elegido por
  error en el calendario) — invisible porque las vistas We Go solo listan
  fechas de hoy en adelante. Se corrigió el dato a 19/08 (con rastro en el
  historial del caso) y el semáforo ahora bloquea guardar citas o We Go
  con fecha anterior a hoy: "Fecha de cita (está en el pasado)".
- **#19 Notificación de agenda con cita y We Go** (migración
  `chat_agendado_con_cita_y_wego`, solo base de datos): validado que la
  notificación de QLZ834 SÍ llegó (respuesta 200 de Google) pero como
  respuesta dentro del hilo del caso y sin datos de agenda. El mensaje de
  "Actualización solicitud agenda" ahora incluye 📅 fecha/hora de la cita
  y asesor de taller, y 🚗 fecha/hora del We Go con quién recoge y la
  dirección. Verificado en vivo con el mismo caso.
- **#20 We Go con visibilidad propia** (v1.26.0, spec
  2026-08-14-wego-notificaciones-y-recordatorio; migraciones
  `wego_notificacion_hilo_propio`, `wego_notificacion_fix_trayectos`,
  `wego_recordatorio_diario`): (a) al agendar un We Go —o cambiarle
  fecha/hora— el grupo de la sede recibe "🚗 We Go agendado" como mensaje
  nuevo con hilo propio (aplica a cualquier gestión, no solo casos
  internos; verificado en vivo con QLZ834); (b) recordatorio automático
  diario 4:00 pm (pg_cron, job `recordatorio_wego_diario`) con los We Go
  del día siguiente por sede: hora, placa, cliente, teléfono, dirección y
  quién recoge; (c) la tabla "We Go agendados" del Control ganó columnas
  Teléfono y Dirección (el Modo TV no las muestra, por datos personales).
- **#21 Paquete del 17/08** (v1.27.0): (a) el panel "Agendas por ciudad"
  del Modo TV se REEMPLAZA por la matriz "📆 Agendas por día y ciudad
  (mes en curso)": ciudades en filas, días 1–31 en columnas y el número de
  agendas por celda (por fecha de CITA, consultada aparte del rango de
  radicación), con el día de hoy resaltado, fila Total y resumen "X de N
  días con agenda"; las selecciones de paneles guardadas descartan sola la
  clave del panel retirado;
- **#22 Gestionar importados crea gestión nueva** (v1.27.1): Karen
  gestionó el registro importado de NXM893 (reasignado por el coordinador
  desde la ficha) y el panel actualizó la fila de julio: la gestión del
  20/08 quedó con radicación 10/07, invisible en Control. Datos
  corregidos: la fila se convirtió en la gestión real del 20/08 (cita
  26/08 · Karen) y el registro importado de julio se re-creó como solo
  consulta, ambos con rastro en el historial. Código: al guardar desde el
  panel sobre un caso `tipo_radicacion='Importado'`, se crea una gestión
  NUEVA radicada hoy y el importado no se toca. Verificado: única placa
  afectada (barrido por `actualizado_en` sobre los 1.263 importados).
- **#23 Aviso de placa nueva + fusiones** (v1.28.0): al guardar una
  gestión cuya placa crearía un vehículo NUEVO para un cliente que ya
  tiene otras, el panel pregunta antes: "¿es otro vehículo o corrección de
  placa?" — si es corrección (cliente con un solo vehículo), la placa del
  vehículo existente se renombra y no se crea el duplicado. Datos: se
  fusionaron NZY904→NXO081 (Jonathan Andrés) y MXM930→NXM930 (Deisy
  Velásquez), moviendo las gestiones a la placa real y eliminando el
  vehículo fantasma, con rastro en el historial. Barrido de 29 clientes
  con 2+ placas: Pablo confirmó que TJR740/TJR739 y PAT811/PAT820 son
  clientes con dos vehículos reales (se conservan); ABC123→LYK926 (María
  Yaneth) y AAA001→OZZ539 (Daniela Ramírez) se unificaron hacia la placa
  real; el cliente de prueba "validar" (3100000000) queda señalado sin
  tocar. Además los imports de las
  librerías (`src/lib/*.js`) quedaron versionados en app.js para evitar
  módulos cacheados viejos tras un deploy.
- **#24 Seguimientos se cierran solos al agendar** (migración
  `cerrar_seguimientos_al_agendar`, solo base de datos): trigger que, al
  guardar una gestión AGENDADA, cierra los seguimientos activos del mismo
  vehículo (fecha_seguimiento → null, con nota "Cerrado automáticamente"
  en el historial) — la cola no acumula llamadas a clientes ya agendados.
  El aviso de placa nueva (#23) NO cubría este flujo. Limpieza inicial:
  3 casos cerrados (LUT225, NQL041 y QSS367, este último con cita ya
  cumplida del 06/08). Verificación final: 0 seguimientos activos con
  agenda posterior.
- **#25 Guardados parciales ya no borran datos** (v1.28.1): el guardado
  de cliente y vehículo ahora escribe SOLO los campos que traen valor —
  radicar con solo placa ya no desvincula el cliente del vehículo ni
  borra nombre/marca/modelo/km conocidos (así LUT225 quedó "Sin cliente
  asociado"). Reparación de datos: 3 vehículos re-vinculados a su cliente
  y 3 gestiones completadas desde su vehículo (LUT225 → Alvarado Aroca).
  Inventario restante para organizar: 13 vehículos y 13 gestiones sin
  cliente (radicados solo con placa, sin fuente — se completan al
  contactar y ya no se pierden), 1.055 nombres provisionales del import
  (se completan solos al gestionar) y 13 nombres basura tipo
  "VALIDAR"/"Sin nombre".
- **#26 Ingesta automática de leads Meta** (spec
  2026-08-21-ingesta-leads-meta; migraciones `ingesta_leads_meta` +
  `ingesta_leads_cortes_diarios`; Edge Function `ingestar-leads`): dos
  cortes diarios (8:00 am y 3:00 pm) leen las hojas de leads KIA y Honda
  y crean casos internos con marca "Lead": teléfono → cliente, placa y
  vehículo EN LA NOTA para validar al llamar (un lead no es información
  verificada, no crea vehículos), tipo por campaña (tapetes/accesorios/
  cover → Accesorios·A, colisión → Especializada·B, resto →
  Mantenimiento·A), sede por ciudad, rotación en bloques de 5 replicada
  en el servidor (`colas_rotacion` + `siguiente_asesor_rotacion`), dedupe
  por id del lead (`leads_ingestados`) y notificación al chat de la sede
  con el trigger existente. Carga inicial desde el 21/08. PENDIENTE:
  compartir ambas hojas como "cualquiera con el enlace: lector" para que
  la función pueda leerlas (la corrida de prueba devolvió 401). (b) direcciones y mapas de Cartago (Cl. 10 # 6-21) y
  La Dorada (Cra. 2 # 21-09, Obrero) actualizados en Contactos y Sedes;
  (c) cotizador re-sincronizado con el libro actual: 432 de 449 kits
  habían cambiado de precio, el libro consolidó revisiones (53 grupos de
  precios), modelo nuevo Sportage NQ5 1.6, 43 horas de MO actualizadas y
  combo "Lavado Moto" agregado — seeds regenerados desde el propio libro y
  fórmula de descuento validada en los 439 kits (0 desajustes; ejemplo
  SONET agrupado 10% = $683.959 con los repuestos nuevos). Nota: 60 kits
  del libro no tienen horas en "Listados de Kits 2" (el propio Excel no
  calcula MO por horas ahí); el CRM usa el respaldo MO de precios +
  alineación.
- **#28–#30 (v1.30.0)**: (a) origen nuevo `lead_posventa` ("Leads
  posventa") en el enum y en la Edge Function `ingestar-leads` v3 — sigue
  siendo caso interno (bandeja, cola y rotación) pero se ve con badge
  propio en Control y en el detalle; filtro **Origen** en Control y, al
  elegir Leads posventa, bloque "Efectividad de leads posventa": recibidos,
  sin gestionar, contactados (tasa de contacto), agendados y efectividad
  (agendados ÷ recibidos), por asesor y por marca (KIA/Honda). Los 2 leads
  ya ingresados se reclasificaron. Pendiente (acordado): embudo dedicado
  por campaña cuando haya 2–3 semanas de datos. (b) Matriz del TV: ahora
  toma las gestiones radicadas en el rango del tablero y muestra solo los
  días (pueden cruzar de mes) en que quedaron agendadas sus citas, por
  ciudad. (c) Tarjeta de cotización con identidad Armotor: cabecera y pie
  azul petróleo (#1F2D3A), Montserrat, rojo Armotor en precio/acentos,
  chip "Aplica términos y condiciones" + "Precios sujetos a variación" y
  "Armotor le pone motor a tu vida" resaltado; usa
  `assets/logo-armotor-blanco.(svg|png)` si existe (pendiente que Pablo lo
  cargue; mientras tanto logo en texto).
- **#31 (solo Supabase, sin cambio de código en el repo)**: la lectura por
  CSV (gviz) omite filas ocultas/filtradas; el 28/08 en la noche el corte
  vio solo 4 kits (TASMAN) y, fiel al libro, eliminó los otros 434 —
  quien tenía caché local buena (Johana) no lo notaba, quien recibía datos
  frescos (Juan Manuel) veía el selector de modelos vacío. Corrección:
  (a) datos restaurados desde el export completo del libro (438 kits, 43
  modelos, 390 con horas, TASMAN incluido), registrado en
  `cotizador_sync_log`; (b) Edge Function `sincronizar-cotizador` v3 con
  guarda: si el libro devuelve menos de la mitad de los kits que ya tiene
  el CRM, aborta sin modificar nada y deja el motivo en la bitácora
  (verificado en vivo: abortó con 4 vs 438). PENDIENTE del equipo del
  analista de datos: desocultar las filas de "Kits Kia" — mientras sigan
  ocultas el corte nocturno aborta (protegido) y los cambios nuevos del
  libro no entran al CRM. Regla operativa: no dejar filtros ni filas
  ocultas guardadas en esa hoja.
- **#32 Ingesta de no-ingresos al taller** (spec
  2026-08-31-ingesta-no-ingresos-taller; migraciones `origen_no_ingreso` +
  `ingesta_no_ingresos_taller`; Edge Function `ingestar-no-ingresos`;
  v1.31.0): una rutina programada de Claude lee el buzón del director CX
  (lun–sáb 7:30 am–2:00 pm, cada 20 min) y cada correo "ALERTA: Vehículo …
  no ha llegado" de auxsistemas se convierte en caso interno con marca
  "No ingresó" y origen propio. Asignación: si la placa tiene gestión
  agendada en el CRM en los últimos 45 días vuelve al asesor CETA que la
  agendó (si sigue activo); si no, rotación Cola A. Sin chat (grupo
  "No ingresos" sin webhook). Dedupe por placa+fecha
  (`no_ingresos_ingestados`). Control: filtro Origen "No ingresó taller" +
  bloque "Recuperación de no-ingresos" (recibidos, contactados,
  reagendados, tasa por asesor). Backfill 29–31/08: 7 alertas → 7 casos,
  6 con match al asesor que agendó y 1 a rotación; dedupe verificado.
  NOTA OPERATIVA: la rutina corre mientras la app de Claude esté abierta
  en el equipo del director; si está cerrada, se pone al día al abrirla
  (el dedupe evita duplicados). Si IT comparte el sheet o un webhook, se
  migra el puente sin tocar el CRM.
- **#33 Resultado "Reagenda" (v1.32.0)**: nueva tipificación 🔁 Reagenda en
  el panel, disponible en todas las gestiones. Abre las mismas secciones
  que Agendado (asesor de taller, fecha y hora de cita, We Go, cotización,
  adicionales) con las mismas validaciones; la nota Quiter inicia con
  "REAGENDA (NO INGRESÓ A CITA ANTERIOR)". Enum `reagendado` en Supabase;
  el chat de Citas Taller notifica con "📅 Cita (reagendada)"; el trigger
  que cierra seguimientos al agendar también aplica; las reagendas cuentan
  como agendas en Control, Modo TV, matriz de citas y en las tarjetas de
  efectividad de leads y recuperación de no-ingresos; el match de 45 días
  del ingestor de no-ingresos también reconoce citas reagendadas.
- **#34 We Go con Reagenda (v1.32.1)**: al crear la tipificación Reagenda
  (#33) quedaron por fuera dos automatizaciones de We Go: el trigger
  `notificar_wego` (hilo en el chat de la sede) y `recordatorio_wego`
  (resumen diario de la víspera) solo disparaban con resultado
  "agendado". Ambos actualizados para incluir `reagendado` (el mensaje
  dice "We Go agendado (reagenda)"). Además, el caso OZZ565 (no-ingreso
  → Reagenda de Karen, 01/09) quedó guardado SIN We Go
  (`we_go_aplica=false`): el switch no estaba activo al guardar — se pidió
  regestionar el caso activando We Go. Front: ajuste menor para que al
  cancelar un caso activo la sección We Go reaparezca también con
  Reagenda. Verificado el flujo Reagenda+We Go en navegador (sección
  visible, switch y campos guardan en el payload).
- **#35 Rotación con inactivos + panel "Equipo en rotación" (v1.33.0; spec
  2026-09-04-equipo-en-rotacion)**: (a) `siguiente_asesor_rotacion` ahora
  salta a los asesores inactivos al momento de entregar (el bloque de 5
  pudo armarse antes de la inactivación) y el front hace lo mismo con el
  bloque del día guardado en el navegador — verificado: 9 asignaciones
  seguidas en servidor y 6 en front sin tocar a los inactivos; (b) los 2
  pendientes de Mille se repartieron por rotación (NXK576 → Alejandro P,
  PAS447 → Juan Manuel) con registro en historial; (c) nueva sección
  "Equipo en rotación" en Configuración (coordinador/administrador):
  switch Operativo por asesor CC vía RPC `set_asesor_operativo` (valida el
  rol en el servidor y reinicia los bloques), contador de pendientes y
  botón "Repartir pendientes" (`repartir_pendientes`, reasigna por
  rotación con historial). Al cambiar un estado el front limpia su bloque
  local y recarga la lista de activos.
- **#36 Leads posventa duplicados por corridas "a ciegas" (fix
  `ingestar-leads` v4 / `ingestar-no-ingresos` v3, 15/09)**: durante la
  degradación de Supabase del 12-13/09, en 3 corridas del cron (12/09
  8:00am, 13/09 8:00am y 3:00pm) la lectura inicial de `leads_ingestados`
  falló y la función continuó con la lista de dedupe vacía: re-creó los 12
  leads vigentes en cada corrida (36 gestiones duplicadas, repartidas por
  rotación y gestionadas de nuevo por los asesores). La anotación en la
  tabla de control también fallaba en silencio (llave duplicada sin
  verificar). Fix en dos capas: (1) **fallo cerrado** — si la lectura de la
  tabla de control falla, la corrida se aborta y lo reporta, nunca procesa
  a ciegas; (2) **reserva previa** — el lead/alerta se reserva en la tabla
  de control ANTES de crear la gestión usando la llave única de la base de
  datos como candado (si la reserva ya existe se salta; si la gestión
  falla, la reserva se libera para reintentar). Mismo blindaje aplicado a
  `ingestar-no-ingresos` (UNIQUE placa+fecha). Verificado en vivo: corrida
  manual de leads → 0 nuevos/0 duplicados; alerta repetida de no-ingreso →
  `duplicados: 1` sin crear nada. Limpieza: eliminadas las 36 gestiones
  duplicadas del 12-13/09 (ninguna tenía cita agendada; se conservan las
  12 originales). Hallazgo colateral: en la hoja de Honda la fila del lead
  `l:1574831480750607` (22/08, ingresado como Jhon Freddy Bedoya) hoy
  muestra otra persona (Marco Aurelio Ospina, tel. +1 314…) — la
  sincronización de Meta parece reescribir filas; pendiente validar con
  quien administra las hojas.
- **#37 Control mostraba rangos incompletos — tope silencioso de 1.000
  filas (v1.33.1)**: al revisar por qué el Control solo mostraba 6 de los
  12 leads (rango 01/08–15/09), se encontró que PostgREST devuelve máximo
  1.000 filas por consulta aunque el cliente pida más: el rango tenía
  1.786 gestiones y las 1.000 más recientes llegaban solo hasta el ~24/08,
  ocultando todo lo anterior (entre eso, 6 leads con los 2 agendados). La
  advertencia de "rango muy grande" tampoco saltaba porque está calibrada
  al tope propio (2.000). Fix: `listarGestiones` ahora pagina con
  `range()` de a 1.000 hasta completar el límite pedido — aplica a
  Control, Modo TV y exportes que usan la misma consulta. Los 12 leads y
  los 2 agendados vuelven a verse completos en el rango.
- **#38 We Go guardado sin cliente (EOY654, v1.33.2)**: una re-gestión
  para agregar We Go se guardó sin teléfono; como el cliente solo se
  vincula por teléfono, la gestión quedó sin nombre ni contacto y el
  aviso de We Go al taller salió vacío, aunque el vehículo SÍ tenía dueño
  registrado (dato corregido a mano el 22/09). Fix en dos capas:
  (1) el semáforo ahora exige **Teléfono** para Agendado/Reagenda y para
  Seguimiento (una cita o un recontacto sin teléfono no deberían poder
  guardarse); (2) red de seguridad en el guardado — si aún así llega una
  gestión sin teléfono pero la placa ya tiene dueño en el CRM, la gestión
  se vincula automáticamente al cliente del vehículo. Verificado en
  navegador: el botón se bloquea con "Falta: Teléfono" y se libera al
  digitarlo.
- **#39 Ingreso intermitente — expulsión por fallo transitorio al validar
  el perfil (v1.34.2)**: al abrir el CRM, si la consulta del perfil en
  `usuarios` fallaba por red lenta o timeout, el código la confundía con
  "usuario no autorizado": mostraba ese mensaje, cerraba la sesión de
  Google y obligaba a loguearse de nuevo — el "ingreso intermitente" que
  reportaban los asesores (verificado: Supabase operacional, logins del
  día exitosos y decenas de sesiones re-creadas por usuario). Fix con la
  regla de fallo cerrado (#36): el error de consulta ahora LANZA en vez
  de devolver null, el arranque reintenta 3 veces con espera progresiva
  y, si la red sigue caída, conserva la sesión y pide recargar — solo
  una respuesta real de "no existe / inactivo" cierra la sesión.
- **#40 Ingesta de leads: pestañas nuevas, columnas corridas y alerta a
  Mercadeo (Edge Function v6–v8, 20-21/10)**: Mercadeo creó pestañas
  nuevas en el libro KIA que la ingesta no leía (12 leads de octubre sin
  cargar) y uno de los formularios de Meta entrega las columnas corridas
  (teléfono en full_name y cédula en phone_number). La ingesta ahora lee
  las 4 pestañas, encuentra el celular por patrón (10 dígitos iniciando
  en 3) entre los campos candidatos, y en cada corrida compara la lista
  de pestañas del libro contra las configuradas: si aparece una nueva,
  radica UN caso interno "Alerta" (candado tab:<sheet>:<gid>) para
  escalar a Mercadeo. Probada E2E; los 12 leads quedaron cargados con
  teléfonos correctos.
- **#41 Cotizador: los mantenimientos impares mostraban alineación
  (v1.34.3)**: Gasolina e Híbrida no tenían parametrizados los cortes
  impares (5.000, 15.000…) en el detalle del cotizador; el buscador de
  "km más cercano" (hecho para eléctricos) los resolvía al par vecino,
  que SÍ incluye "Alineación, Balanceo y Rotación de Llantas". Validado
  contra el Manual de Garantías KIA Gasolina/Diésel (Drive): los impares
  NUNCA llevan alineación en ningún combustible. Se parametrizaron los
  31 cortes impares (15 Gasolina + 16 Híbrida) con la estructura del
  impar Diésel ya validada, sin urea (específico diésel), con la
  alineación explícita en el "No incluye". El valor/descuento NO se
  tocó (pendiente validación del analista sobre restar las horas de
  alineación en impares — regla del Excel, piloto #17).
- **#41b Cotizador: descuento sin alineación en impares (v1.34.4)**: el
  analista ajustó la fórmula B10 del libro (hojas de asesor): en los
  cortes impares las horas de alineación ya no entran a la base del
  descuento. El CRM replica la regla por el km real del kit (impar =
  termina en 5.000): base de descuento = solo horas del kit; en pares
  sigue sumando la alineación. Verificado con SOLUTO impar al 10%:
  base $443.037 → $286.671 (ya no se descuenta una alineación que no se
  hace). Sincronizado el libro (439 kits, 371 horas actualizadas). DOS
  avisos para el analista: (1) la fórmula del Excel usa SEARCH("5") y
  captura también 50.000/150.000 y los kits-lista que contienen "50" —
  en el Excel esos PARES pierden la alineación por error; el CRM usa el
  km real y la mantiene; (2) la hoja "Cotizador hpuerta" quedó con la
  fórmula vieja (siempre suma alineación).
- **#42 Formulario de radicación de casos (v1.35.0; spec
  2026-10-24-formulario-radicacion-casos)**: los casos que el taller y los
  comerciales pedían por el chat de Google llegaban incompletos y el
  campo "grupo de chat" estaba desordenado (382 "Otros", 108
  "OTROS/otros", textos de repuestos por un CSV corrido). Nueva página
  `radicar.html` (enlace con clave, sin login, pensada para celular):
  Taller → sede + nombre de la lista de asesores de taller, hilo en el
  grupo de su sede; Comercial → nombre de la lista nueva de comerciales,
  hilo siempre en "Citas Taller"; "taller donde se atenderá" separado y
  obligatorio (es la sede del caso). Edge Function `radicar-caso` valida
  todo de nuevo, aplica propiedad por placa (10 días) o rotación, y si la
  placa ya tiene caso abierto suma la solicitud a ese caso y la publica
  en su hilo. Configuración: lista de comerciales (coordinador/admin) y
  enlace/clave (admin). Tablas `asesores_comerciales`, `app_config`,
  `radicaciones_log` (auditoría + máximo 8 envíos por minuto por IP).
- **#43 Encuestas en casos internos (v1.35.1; spec
  2026-11-26-encuestas-casos-internos):** tipos de servicio "Encuesta
  marca" y "Encuesta Armotor" en Cola B (sin Cotización ni We Go). Con
  motivo de encuesta el panel solo ofrece No contesta, Efectiva ·
  satisfecho, Efectiva · insatisfecho, No contactar, Gestión de compañero
  y Seguimiento; insatisfecho exige observación; km no obligatorio.
  Enum `resultado_gestion` + `encuesta_satisfecho`/`encuesta_insatisfecho`
  (migración `resultado_encuestas`). No aplica al formulario externo.
- **#44 Inactivar asesor en Configuración fallaba (27/11):** la función
  `set_asesor_operativo` reiniciaba `colas_rotacion` con un UPDATE sin
  WHERE; la protección pg_safeupdate de Supabase lo rechaza ("UPDATE
  requires a WHERE clause") y revierte también el cambio de estado.
  Corregido con WHERE explícito (`cola in ('A','B')`), migración
  `fix_set_asesor_operativo_where`. Lección: toda función que actualice
  tablas completas debe llevar WHERE.
- **#45 We Go agendados incompletos (30/11, v1.35.2):** la vista leía la
  caché local, que solo trae las 500 gestiones más recientes por fecha de
  creación. NXL004 (We Go 04/12, creada el 20/11) era la #559 y quedaba
  por fuera. Ahora `refrescarGestiones` trae además todas las gestiones
  con We Go o cita de hoy en adelante (`listarGestionesFuturas`) y las
  fusiona por id; corrige también citas próximas y el aviso de franja.
  v1.35.3: `setGestionesLocal` recortaba la caché a 500 y volvía a
  descartar las futuras añadidas al final; ahora conserva siempre las que
  tienen We Go o cita de hoy en adelante.
- **#46 Exporte Excel en Control de Gestión (v1.36.0; spec
  2026-11-30-exporte-excel-control):** botón "Exportar Excel"
  (administrador, coordinador, analista; permiso `exportar`) que descarga
  una fila por gestión con exactamente lo que muestra la tabla. Filtros
  nuevos en Control y Modo TV: tipo de servicio (sin distinguir
  mayúsculas/espacios) y sede. SheetJS 0.18.5 por cdnjs al primer uso.
- **#47 Bujías y tensor "No incluido, sujeto a inspección" (18/12, v1.36.1):**
  en 50.000/100.000/150.000 el cotizador los mostraba como incluidos, pero
  ningún kit de Quiter trae bujías y el tensor solo aparece en el Sorento
  MQ4 3.5 de 50.000. Pasan a no incluido en panel, tarjeta, mensaje al
  cliente, guion y plantilla 4.1. La correa de accesorios sigue incluida
  (los kits la traen). Pendiente: rutina por año de matrícula y contenido
  por kit, a la espera de aprobación del Director de Posventa.
- **#49 Enlace "Abrir encuesta" en la nota (23/12, v1.36.2):** en la tarjeta
  de Casos internos, el detalle del caso y el aviso "Gestionando caso
  interno", la URL de la nota del solicitante se muestra como un solo enlace
  "Abrir encuesta" que abre en pestaña nueva. Las encuestas llegan solas desde
  la hoja diaria por `ingestar-encuestas` (spec 2026-12-22-ingesta-encuestas).
