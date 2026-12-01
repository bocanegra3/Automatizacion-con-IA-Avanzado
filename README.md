# Preentrega 4 — Mesa de Ayuda IT con integraciones

Proyecto integrador de Automatización con IA Avanzada — n8n.

## Qué contiene

- `checkpoint4_nombre_apellido.json`: **workflow principal**, Gmail Trigger, IF anti-autorespuesta, entrada normalizada, llamada al Core, limpieza Set, HubSpot look up y alta condicional, borrador de Gmail y aviso de Slack.
- `IT_CORE_HELPDESK_MEMORIA.json`: **sub-workflow**, construido a partir de nuestro módulo 3; mantiene el Manager IT, el registro y memoria de Airtable, el contador, los resúmenes IA y la ejecución de los dos Workers existentes.
- `IT_WORKER_DIAGNOSTICO` y `IT_WORKER_TICKETS`: **ya existen en tu instalación** y son dependencias. Para un repositorio totalmente reutilizable, exportar sus JSON originales y subirlos también (no están incluidos porque aún no se compartieron sus archivos).

**Estado:** plantillas revisadas estructuralmente, pendientes de conectar y probar en tu n8n. No declarar que las credenciales están conectadas ni las pruebas superadas hasta verificarlo.

## Importación — orden recomendado

1. Mantener sin cambios el workflow del módulo 3 como respaldo.
2. En n8n, importar `IT_CORE_HELPDESK_MEMORIA.json` como nuevo workflow. Asignar sus credenciales de **Airtable** y **DeepSeek**. Comprobar que `Ejecutar - Worker Diagnostico` y `Ejecutar - Worker Tickets` apunten a los dos Workers existentes, con **Wait for Sub-workflow Completion ON**.
3. Importar `checkpoint4_nombre_apellido.json` como workflow principal. En **Ejecutar - CORE HELP DESK** seleccionar en el selector el workflow `IT_CORE_HELPDESK_MEMORIA` recién importado. El archivo incluye un identificador marcador que DEBE reemplazarse.
4. Seleccionar las credenciales **OAuth2** de Gmail (Trigger, Create Draft y Marcar como leído), HubSpot (Look up / Crear contacto) y Slack. No escribir tokens dentro de parámetros ni subirlos a GitHub.
5. En **Slack - Notificar equipo**, seleccionar un **canal de prueba** (el archivo trae un valor marcador). Invitar a la aplicación Slack al canal y comprobar el permiso de publicación.
6. En Gmail, usar una cuenta/casilla de prueba. Gmail Trigger comprueba mensajes sin leer. **No activar** el workflow antes de verificar los filtros para evitar procesar correo real existente. Confirmar que el Trigger entrega `From`, `Subject`, `textPlain` o `snippet` según la versión de tu n8n; ajustar `Set - Normalizar correo` si es necesario.
7. En HubSpot, validar que la búsqueda utiliza la propiedad **email** y que la operación de alta en tu versión figura como **Create or Update (upsert)**. Antes de un alta, el IF revisa el resultado de la búsqueda y corta la creación si ya existe. Cargar 3 o 4 contactos de prueba como pide la consigna.
8. Probar todos los nodos. Si la interfaz de tu versión cambia el nombre de una operación, seleccionarla explícitamente antes de publicar la automatización.

## Cuatro controles obligatorios

1. **Anti auto-reply**: `Gmail Trigger - Solicitudes` → inmediatamente `IF - Anti auto-reply`. La rama **True** termina en STOP para asuntos automáticos y remitentes noreply; **False** continúa.
2. **Look up antes del alta**: `HubSpot - Look up contacto` → `IF - Contacto existe`; True no crea, False crea/actualiza solo tras búsqueda.
3. **Human in the loop**: `Gmail - Create Draft (HITL)` guarda un borrador **sin enviarlo**. Una persona debe revisarlo y enviarlo manualmente. No usar `Gmail Send Message`.
4. **Limpieza de payload**: `Set - Limpiar payload CRM` y `Set - Limpiar payload Slack` descartan los archivos binarios y objetos grandes, conservan texto limitado y validan el email con `IF - Correo valido`.

## Pruebas de regresión (marcar y documentar resultados)

- [ ] A — Llega un correo de prueba válido: se ejecuta el Core y se obtiene un diagnóstico/ticket/revisión humana.
- [ ] B — Asunto `Auto-reply` o `Out of office`: el IF toma True; no se crea contacto, borrador ni aviso.
- [ ] C — Remitente `no-reply@...`: no se procesa.
- [ ] D — Correo sin remitente válido o cuerpo: se rechaza antes de CRM.
- [ ] E — Email que ya está en HubSpot: Look up devuelve contacto y no se crea otro.
- [ ] F — Email nuevo: búsqueda sin registros; se crea un único contacto.
- [ ] G — Gmail Create Draft: aparece un borrador, **no hay ningún mensaje enviado**.
- [ ] H — Slack: el canal recibe un aviso breve sin binarios ni cuerpo masivo.
- [ ] I — Correo procesado: queda leído, para reducir reejecuciones del trigger.
- [ ] J — Airtable: Session_ID del correo se corresponde con `email:<threadId>` y no se mezclan otras sesiones.
- [ ] K — Sub-workflows: tickets y diagnóstico devuelven resultados y Wait for completion continúa ON.

## Autenticación y mínimo privilegio

Configurar OAuth2 con los permisos específicos requeridos por cada nodo. Revisar las autorizaciones en la pantalla de credenciales: Gmail lectura, creación de borradores y marcado como leído; HubSpot lectura/escritura de contactos; Slack escritura de mensajes al canal de prueba. No conceder acceso a todos los recursos cuando se pueda restringir. **No** adjuntar capturas mostrando tokens o secrets.

## Evidencia de las credenciales

Agregar en esta sección una **captura real** de `n8n > Credentials` con las tres conexiones OAuth2 activas, ocultando cualquier secreto.

`[PEGAR AQUÍ CAPTURA DE CREDENTIALS: HUBSPOT, GMAIL Y SLACK]`

## Publicación

Exportar desde n8n el workflow principal **después de completar** las credenciales, conexiones y pruebas, reemplazando `checkpoint4_nombre_apellido.json` con esa exportación final (renombrar con nombre y apellido reales según consigna). Subir el JSON principal, el CORE, los Workers y este README a un repositorio público. Copiar el enlace público del repositorio en Ticher.

**Importante:** la importación de un solo JSON no puede recrear automáticamente los Workers ni las credenciales. El proyecto completo depende de los demás workflows y su configuración local. Si la rúbrica exige un solo `.json`, acompañarlo igualmente de los JSON de dependencias y documentar los pasos de vinculación.
