# Plan de automatización de búsqueda de empleo con Claude Code
Candidato: Marlon David Pérez Almachi · Fecha: 17/12/2026

## 1. Objetivo y meta realista
- Meta pedida: 50 entrevistas antes de fin de año. Quedan ~2 semanas, que además son de fiestas, cuando casi no se contrata. Una entrevista depende de que la empresa responda: con una tasa típica de 5–10 % de respuesta, 50 entrevistas requieren entre 500 y 1 000 postulaciones bien hechas.
- Meta propuesta:
  - Hasta el 31/12: dejar la automatización funcionando y enviar 100 postulaciones adaptadas.
  - Enero–febrero 2027 (cuando se reactiva la contratación): 25–35 postulaciones diarias, para llegar a 50 entrevistas.

## 2. Qué hace Claude y qué hace Marlon
| Paso | Quién | Tiempo de Marlon |
|---|---|---|
| Buscar ofertas nuevas cada día | Claude (automático) | 0 min |
| Filtrar y puntuar contra el perfil | Claude | 0 min |
| Elegir el CV base y adaptarlo a la oferta | Claude | 0 min |
| Redactar el correo y dejarlo en Gmail como borrador | Claude | 0 min |
| Registrar todo en la hoja de seguimiento | Claude | 0 min |
| Revisar los borradores y pulsar Enviar | Marlon | ~1 min por oferta |
| Seguimiento a los 7 días si no hay respuesta | Claude redacta, Marlon envía | ~1 min |

Marlon siempre revisa antes de enviar: evita postular a ofertas falsas, enviar datos erróneos o quedar marcado como spam.

## 3. Arquitectura
```
 FUENTES                      PROCESO DIARIO (Claude Code, Rutina 7:00)          SALIDAS
 ─────────                    ─────────────────────────────────────────         ────────
 Alertas de empleo en Gmail ┐  1. Recolectar ofertas nuevas                     Borradores en Gmail
 (LinkedIn, Multitrabajos,  ├─>2. Quitar duplicadas y ya postuladas  ──────────> CV PDF adaptado
  Computrabajo, Indeed,     │  3. Puntuar 0–100 contra el perfil maestro        Fila en hoja de seguimiento
  Encuentra Empleo)         │  4. ≥ 70 puntos: elegir y adaptar CV              Resumen diario al celular
 Búsqueda web de avisos     │  5. Redactar correo con asunto pedido
 Avisos que Marlon pega ────┘  6. Guardar borrador + registrar
```

### Componentes en este repositorio (`busqueda-empleo/`)
| Componente | Archivo | Función |
|---|---|---|
| Perfil maestro | `04_Perfil_base/perfil_maestro_marlon.md` | Única fuente de datos; nada se inventa fuera de él |
| Plantillas de CV | `01_CV_por_perfil/fuentes_editables/*.html` | 4 perfiles base: Automatización e IA, Infraestructura, Web Master, Desarrollador Web |
| Generador de CV | `scripts/generar_cv.py` (por construir) | Toma una plantilla + palabras clave de la oferta y produce el PDF |
| Skill `postular` | `.claude/skills/postular/SKILL.md` (por construir) | Pegas un aviso y sale CV + correo + registro en un paso |
| Seguimiento | `03_Seguimiento/postulaciones.csv` (luego Google Sheets) | Estado de cada postulación |
| Rutina diaria | Rutina de Claude Code (por crear) | Corre el proceso completo cada mañana sin que Marlon abra nada |

### Puntuación de cada oferta (0–100)
- 40 pts: coincidencia de requisitos técnicos con el perfil maestro.
- 20 pts: cargo dentro de los 4 perfiles objetivo.
- 15 pts: ubicación/modalidad aceptable (Guayas, Cuenca, remoto).
- 15 pts: nivel accesible (junior/semi-senior, ≤ 3 años de experiencia).
- 10 pts: tiene correo o vía de postulación clara.
- Descarte automático: avisos sin empresa ni correo verificable, que pidan pagos, o duplicados.

## 4. Fuentes de ofertas y cómo se leen
| Fuente | Método | Nota |
|---|---|---|
| LinkedIn Empleos | Alertas por correo a Gmail | No se hace scraping (lo prohíben sus términos) |
| Multitrabajos / Computrabajo / Indeed | Alertas por correo a Gmail | Crear 4 alertas, una por perfil |
| Encuentra Empleo (Ministerio del Trabajo) | Alerta o búsqueda web | Sector público |
| Instagram / grupos de empleo | Marlon pega el aviso en el chat | La skill `postular` lo procesa |
| Búsqueda web | Claude busca "ingeniero sistemas Guayaquil empleo", etc. | Complementario |

Palabras clave de las alertas: desarrollador web, analista de sistemas, ingeniero en sistemas, soporte TI, infraestructura TI, automatización, n8n, Python, React, Next.js, web master.

## 5. Fases de implementación
### Fase 0 – Orden (HECHA, 17/12)
Carpeta organizada, CV por perfil, correos, perfil maestro, hoja de seguimiento.

### Fase 1 – Skill `postular` (1 día)
Pegas un aviso → Claude puntúa, adapta el CV, genera el PDF, redacta el correo y registra la fila. Reduce cada postulación de ~40 min a ~2 min.

### Fase 2 – Gmail y Google Sheets (1 día)
- Reconectar Google Drive y Gmail en claude.ai (Configuración → Conectores).
- Subir esta carpeta a Drive: `Mi unidad > Búsqueda de Empleo - Marlon Pérez`.
- Hoja de seguimiento en Google Sheets; correos como borradores en Gmail.
- Marlon crea las alertas de empleo en cada portal hacia su Gmail.

### Fase 3 – Rutina diaria automática (medio día)
Rutina de Claude Code a las 7:00 (hora de Ecuador): lee alertas nuevas en Gmail, busca en la web, procesa las ofertas de ≥ 70 pts y deja los borradores listos. Envía un resumen: "Hoy: 12 ofertas, 8 borradores listos".

### Fase 4 – Seguimiento y mejora (continuo)
- Recordatorio de seguimiento a los 7 días sin respuesta.
- Revisión semanal: qué perfil recibe más respuestas, y ajuste de CV y palabras clave.
- Preparación de entrevistas: preguntas probables por oferta.

## 6. Métricas semanales
Ofertas encontradas · Postulaciones enviadas · Tasa de respuesta · Entrevistas agendadas · Perfil con mejor respuesta.

## 7. Lo que se necesita de Marlon
1. Reconectar Google Drive y Gmail en claude.ai (Configuración → Conectores).
2. Confirmar los datos pendientes del perfil maestro (egreso, pretensión salarial, ciudades).
3. Crear las alertas de empleo en LinkedIn, Multitrabajos, Computrabajo e Indeed.
4. Revisar y enviar los borradores cada día (~10–20 min).
5. Los portales con formulario propio (LinkedIn Easy Apply, Multitrabajos) se postulan a mano: Claude deja el CV y las respuestas listos.

## 8. Reglas
- Solo datos reales del perfil maestro; si una oferta pide algo que no está, se marca y no se inventa.
- Ningún correo se envía sin la revisión de Marlon.
- No se hace scraping de sitios que lo prohíben; se usan alertas oficiales.
