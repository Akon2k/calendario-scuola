# Tablero: CalendarioEvaScuola

Las tareas antiguas de ProyectoPrueba no pertenecen a este proyecto. Se conservó
su copia en el respaldo privado de configuración antes de sustituir este tablero.

- [COMPLETADO] CFG-001: Configurar y validar Orchestrator y sus especialistas para este proyecto, sin llamadas a modelos ni cambios en la aplicación.
- [COMPLETADO] UI-001: Vista simple/completa con preferencia por navegador. Ajustada para conservar visible el logo de la Scuola, el reloj/hora, la barra del mes y las pestañas (Calendario, Mensajes y Noticias Scuola), ocultando el ruido visual (listón externo, pronóstico/temperatura y botones secundarios). Verificado con pruebas unitarias y DOM simulado en verde. Código comiteado, pusheado y publicado en producción en GitHub Pages.
- [COMPLETADO] PUB-001: Migrar la publicación de GitHub Pages a Cloudflare Pages. Proyecto `calendario-scuola` desplegado con Wrangler; dominio `https://calendarioscuolar.kamus.site/` con CNAME proxied y certificado emitido (verificado: HTTP 200, certificado válido, manifest/sw/iconos OK); GitHub Pages desactivado y el repo queda solo como respaldo. `publicar.py`, `preparar_push.py`, `config.example.json`, README, `tarea.bat`, `ejecutar.bat` y `.gitignore` actualizados; corrida automática de las 20:00 publicada correctamente. Además se corrigió el CORS de la función `noticias-scuola` (rechazaba el origen nuevo con 403) y se redesplegó. Verificado de punta a punta: PWA reinstalada en el Moto y en el PC, aviso de prueba recibido en ambos (2 enviados, 0 errores, 0 caducas) y 31 suscripciones del origen anterior marcadas caducas. Tokens de despliegue revocados tras la migración.
- [COMPLETADO] UI-002: El calendario abría en marzo cuando hoy quedaba fuera del rango de datos (después de la última evaluación del año). `edufacil/pagina.py` pasa a abrir en el mes más cercano con datos, también en el botón Hoy. Verificado en producción: abre en Diciembre 2026. `test_pagina.mjs` sigue en "mes inicial: Octubre 2026"; su único fallo ("título del 2026-10-26") es previo y ajeno a este cambio.
- [PENDIENTE] REV-001: Auditoría de sólo lectura: datos, calendario, interfaz/PWA, noticias, seguridad, publicación y continuidad del actualizador. Iniciar sólo cuando el usuario pida la revisión.
- [PENDIENTE] REV-002: Consolidar hallazgos de REV-001 por severidad, con archivo/línea, evidencia, reproducción, impacto y propuesta de corrección.
- [PENDIENTE] FIX-001: Acordar con el usuario qué correcciones implementar; no ejecutar automáticamente.

No se ha ejecutado todavía la auditoría REV-001. No marcarla completada por configurar agentes.
El estado del tablero no autoriza commits, publicación, envíos, migraciones ni activación de servicios.

Validación de CFG-001: OpenCode 2.2.2 descubrió Orchestrator como agente primario
y coder-backend, coder-frontend, reviewer y debugger como subagentes, todos sin
modelo forzado. Se conservó la configuración original en logs/orchestrator-backup-20261030-005447/.
Se comprobó la carga por API; no se lanzaron subagentes ni se consumieron consultas a modelos para validar.
