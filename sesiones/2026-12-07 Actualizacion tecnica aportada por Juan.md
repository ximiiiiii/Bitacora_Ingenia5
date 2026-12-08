# Actualización técnica — 07/12/2026

**Proyecto académico:** HUB CONECTA · Equipo INGENIA 5.  
**Fuente recibida:** MiHUB(1).docx y conjunto de 14 capturas, aportados por el responsable de desarrollo a través de Xiomara.  
**Alcance de esta revisión:** lectura del documento e inspección visual de las 14 capturas del ZIP. No se recibieron código fuente ni logs originales de pruebas en estos archivos. Las verificaciones de código y ejecuciones mencionadas a continuación son reportadas por el documento de Juan, no reproducidas durante esta revisión.

## 1. Identificación y evolución

El documento técnico se titula «HUB PROVIDENCIA 8 — Sistema de reservas, accesos y comunidad», con versión documental 07/12/2026. Se mantiene HUB CONECTA como nombre del proyecto académico; el título técnico no se considera cambio oficial de nombre o versión de software sin confirmación.

La implementación reportada amplía el diseño de octubre: cuenta y perfil comunitario; reservas y acompañantes; pases para acceso libre; visitas físicas; actividades e inscripciones; validación administrativa; analítica y exportación.

No se trasladarán estas funciones retrospectivamente a octubre ni se afirmará que todas estaban disponibles durante la feria sin evidencia de versión.

## 2. Tecnologías reportadas

| Componente | Tecnología documentada por Juan |
| --- | --- |
| Backend | Python 3.11+, FastAPI 0.115.4, Uvicorn 0.32.0, Pydantic 2.9.2 |
| Persistencia | SQLite con SQLAlchemy 2.0.36; migraciones no destructivas reportadas |
| Interfaz | HTML/Jinja2 3.1.4, CSS y JavaScript; renderizado de servidor y APIs JSON |
| QR | qrcode 7.4.2, Pillow 10.4.0 y html5-qrcode 2.3.8 |
| Excel | openpyxl 3.1.5 |
| Pruebas y configuración | pytest 8.3.3, HTTPX, python-dotenv y pydantic-settings |

El documento indica ejecución local mediante Uvicorn. No acredita una instancia pública disponible al momento de la revisión. Las capturas muestran una dirección de red de demostración, cuya disponibilidad, configuración y alcance de acceso no se comprobaron aquí.

## 3. Funciones y reglas reportadas

- **Cuentas:** registro, inicio/cierre de sesión y edición de perfil. Registro público asigna usuario; verificación de correo depende de configuración SMTP.
- **Caracterización:** nombre y apellido, RUT, correo, organización, perfil comunitario, intereses, preferencias y UserTAG. El rol técnico usuario/admin es distinto del perfil comunitario.
- **Reservas:** catálogo, calendario, bloqueos temporales de 10 minutos, capacidad, conflictos, una reserva vigente por persona y acompañantes por UserTAG con QR individual.
- **Acceso libre:** pase QR pendiente de validación, vigencia provisional de 12 horas y cancelación antes de uso. Emitir el pase no registra ingreso ni garantiza cupo.
- **Validación:** escáner para reservas, pases y actividades, previsualización, confirmación/rechazo e ingreso manual por UserTAG; controles contra reutilización reportados.
- **Visitas:** ingresos físicos y, según origen, salidas; se distingue visita de reserva y asistencia a actividad para evitar contar varias veces una misma entrada.
- **Actividades:** publicación y estados administrativos, cupos, audiencia, inscripción/cancelación y QR individual de asistencia.
- **Administración:** consultas, filtros, directorio e historial protegidos por rol admin, gestión y exportación.

**Precisiones frente a registros anteriores:** ya no corresponde afirmar de forma absoluta que todo QR pertenece a una reserva, que se excluyen todos los acompañantes o que el prototipo no registra ninguna salida. La fuente reporta tres contextos QR y salida según origen. Esto tampoco permite afirmar permanencia completa de todos los usuarios u ocupación física en tiempo real.

La identificación mediante cuenta y UserTAG no garantiza una persona física única sin controles adicionales. Debe confirmarse cómo se coteja el titular y cómo se atiende a quien no tiene cuenta o teléfono.

## 4. Dashboard: indicadores y alcance documental

El documento describe métricas agregadas con filtros por período, perfil comunitario y espacio; comparación con período equivalente y zona horaria America/Santiago.

| Indicador | Definición reportada |
| --- | --- |
| Personas únicas | Personas distintas con ingreso físico o asistencia efectiva de actividad en el rango |
| Ingresos | Entradas físicas por reserva o pase, evitando duplicar asistencia como entrada |
| Nuevas cuentas | Altas dentro del período |
| Reservas utilizadas | Reservas con visita/ingreso registrado |
| Asistencias | Asistencias efectivas validadas |
| Tasa de asistencia | Asistentes / inscripciones válidas de actividades finalizadas en el rango × 100; sin denominador, «Sin datos» |
| Uso por espacio/perfil | Eventos segmentados por espacio y perfil comunitario |
| Demanda por día/hora | Distribución temporal de eventos |
| Reservas por sala | Horas reservadas según reglas documentadas; no equivalen a permanencia real |

**Cambio de definición:** la tasa anterior corresponde a actividades, no a la tasa de validación de reservas propuesta en octubre. No se mezclarán numeradores ni denominadores.

Los registros históricos sin snapshot pueden recurrir al perfil actual, según el documento, limitando la interpretación histórica de segmentos.

**Alcance visual:** ninguna de las 14 capturas seleccionadas muestra el dashboard analítico. El historial administrativo no lo reemplaza. Los indicadores se respaldan mediante la documentación técnica; no se recibieron cálculos contrastados contra datos de prueba.

## 5. Resultados de pruebas reportados

| Evidencia informada por Juan | Resultado y alcance |
| --- | --- |
| Suite focal de accesos/QR, Excel y filtros | 11/11 aprobadas, según documento |
| Suite completa más reciente | Cuatro pruebas fallidas; no se indica total de pruebas ni se adjunta salida de ejecución |
| Corridas históricas | 49/49 y 46/46 en documentos referidos; no sustituyen el resultado actual |
| Interfaz automatizada | Playwright en varios tamaños y temas reportado; no sustituye prueba física de cámara |
| Disponibilidad al documentar | Servidor local no respondió en esa comprobación; no implica imposibilidad de ejecutarlo |

El documento agrupa fallos en exclusividad/liberación de reservas, destinatarios de notificaciones y reglas de horario/correo. No se proporcionaron identificadores individuales ni mensajes de error, por lo que no se asigna una causa exacta a cada fallo.

**No se declara suite completa aprobada ni porcentaje global.** Solicitar logs, versión, fecha, entorno, causas, correcciones y nueva ejecución. Las once pruebas focales no acreditan por sí solas todas las funciones ni seguridad integral.

## 6. Exportación y datos

El libro descrito tiene cinco hojas: **Asistencias, Visitas, Reservas, Actividades y Resumen**. Las capturas muestran la interfaz de exportación y un libro abierto, pero no sustituyen el archivo XLSX ni una comparación de sus datos.

Las capturas incluyen nombres, correos, UserTAG, QR y tokens. El ZIP y el documento original no se publican aquí sin revisar qué datos son ficticios, autorización o versiones desidentificadas. Las imágenes con códigos deben prepararse para publicación sin habilitar su uso como comprobantes.

## 7. IA, costos y horas

El documento confirma **ChatGPT** para redacción y recursos visuales y **un agente de código de OpenCode** para programación, coordinación del trabajo y diseño. La declaración final debe describir el alcance y revisión humana real, sin atribuir a personas comprobaciones no confirmadas.

No se aporta un registro validado de gastos. Eso no significa costo cero: deben incluirse o distinguirse gastos de stand, impresión y materiales frente a costos técnicos.

La estimación de **172–262 horas-persona** se declara reconstruida por alcance, no medida ni respaldada por planilla. No se tratará como dedicación real. Sustituye solo como nueva referencia provisional la planificación anterior de 90 horas; ambas son estimaciones de etapas distintas, no resultados comparables de ejecución.

## 8. Inventario visual revisado

- Escritorio: inicio, Mi HUB, pase QR, historial de visitas, control de exportación y Excel (6 capturas).
- Móvil: inicio, Mi HUB, pase QR, escáner y previsualización de validación (5 capturas).
- Tablet: inicio, Mi HUB y pase QR (3 capturas).

Los nombres de archivo que aluden a «reserva y QR» muestran en varios casos un **pase de coworking**, que debe identificarse correctamente en pies de figura. El estado válido/pending de previsualización no acredita por sí solo la confirmación definitiva del ingreso.

## 9. Limitaciones y respaldos no visuales

1. Logs de la última suite, total de pruebas y detalle de cuatro fallos; correcciones y reejecución si se realizan.
2. Código o enlace y versión que respalden la implementación, sin credenciales ni base con datos personales.
3. Archivo Excel de prueba y contraste con panel.
4. Evidencia de prueba física QR y flujo sin teléfono/cuenta.
5. Confirmar qué funciones estaban disponibles el 03/12 frente a mejoras posteriores.
6. Costos reales del equipo y estimación de dedicación confirmada.
7. Responsables y reglas de conservación/exportación; autorización del catálogo y parámetros institucionales.

Esta actualización permite corregir la descripción técnica y el alcance del informe, pero no permite declarar todas las observaciones docentes resueltas ni cumplimiento íntegro de validación.



## 10. Complemento de caracterización y evidencias (07/12)

Fuente: MiHUB(1).docx, versión documental 07/12/2026, pp. 2–15, y capturas(1).zip. Se amplía la descripción sin declarar pruebas nuevas.

| Dimensión | Datos o mecanismos reportados | Alcance pendiente |
| --- | --- | --- |
| Perfil | Organización, perfil comunitario, intereses (1 a 8), preferencia de avisos | Categorías específicas no acreditadas visualmente |
| Recurrencia | UserTAG, historial de visitas, fechas y personas únicas | La frecuencia individual puede estudiarse desde el historial; no se acredita un KPI específico de recurrencia |
| Espacios | Espacio, modalidad, motivo de reserva, duración programada, asistentes e ingreso efectivo | Distinguir agenda de uso real; salida solo según origen |
| Comunidad | Inscripciones y asistencias efectivas a actividades | Separar asistencia de entrada física y evitar duplicidades |
| Patrones temporales | Día y hora, rangos y comparación con período previo equivalente | Contrastar cálculo con conjunto ficticio conocido |
| Actividad de hoy | Ingresos y asistencias del día y actividades publicadas actuales/próximas | Indicador descrito en p. 4; respaldo documental |

Las horas reservadas incluyen confirmadas y expiradas/no-show y excluyen canceladas. El uso efectivo requiere visita. El calendario no mide ocupación física en tiempo real. La base SQLite operativa es data/hub.db; las pruebas utilizan base temporal según la documentación. No publicar la base operativa.

| Figuras de MiHUB | Evidencia | Límite |
| --- | --- | --- |
| 1–6, pp. 7–10 | Inicio y catálogo en escritorio, tablet y móvil | Evidencia visual de interfaz |
| 7–9, p. 11 | Pase QR en tres dispositivos | Emisión no equivale a ingreso |
| 10–11, pp. 12–13 | Escáner y previsualización de pase válido pendiente | No acredita confirmación final ni prueba física de cámara |
| 12–14, pp. 14–15 | Historial, Excel abierto y control de exportación | No sustituye XLSX de prueba ni conciliación con panel |

Los originales se conservan fuera del repositorio hasta disponer de copias desidentificadas. El equipo seleccionó estas 14 imágenes como conjunto definitivo; no se requieren capturas adicionales para esta versión documental. El formulario y el dashboard se describen mediante MiHUB, sin evidencia visual específica.

### Dedicación estimada, no medida (p. 6)

| Fase | Horas-persona estimadas |
| --- | ---: |
| Levantamiento, diseño y arquitectura | 20–32 |
| Backend, datos, autenticación y reglas | 55–80 |
| Interfaz, accesibilidad y responsividad | 50–75 |
| Integración, pruebas y correcciones | 35–55 |
| Documentación y demostración | 12–20 |
| Total | 172–262 |

No hay planilla verificable ni costos cuantificados. No utilizar estos rangos como horas reales ni afirmar costo cero.

Referencia: documento interno del equipo, *HUB PROVIDENCIA 8: Sistema de reservas, accesos y comunidad. Documentación funcional, técnica y evidencia visual*, versión documental 7 de diciembre de 2026. Los archivos de código y pruebas citados por el documento no se recibieron directamente.



## 11. Contraste con el informe final definitivo

El informe final de 58 páginas, facilitado por el equipo, declara en p. 18 que INGENIA 5 dispone del código fuente. Esto es compatible con que los archivos de código y logs originales no fueran entregados para esta revisión documental. No se acredita una versión o commit específico ni se ha inspeccionado el código independientemente.

**Prototipo de demostración:** https://hub-providencia.tailaf2d6a.ts.net/ (disponibilidad no verificada de forma independiente).

El informe confirma las tres modalidades, los indicadores y la diferenciación de reservas, visitas y asistencias; mantiene los casos de concurrencia como validación complementaria. La aprobación manual y modificación directa de reservas no forman parte del alcance funcional acreditado. La atención a personas sin cuenta se presenta como propuesta complementaria; para usuarios registrados sin teléfono se contempla UserTAG.

La estimación de 172–262 horas-persona se valoriza en el informe a $5.000 por hora: $860.000–$1.310.000, con escenario central de 217 horas y $1.085.000. Son valores referenciales, no gastos efectuados.

Se mantienen las 14 capturas originales como inventario disponible, sin afirmar que todas estén publicadas ni que acrediten cada operación. No se solicitan nuevas imágenes. Los resultados de pruebas se mantienen sin cambios: 11/11 focales y cuatro fallos de suite completa.

[Volver al índice](../README.md)
