# Mi jornada · iPhone y GitHub Pages

Aplicación estática en español. No requiere Python ni un servidor de datos. Los cálculos se ejecutan en el dispositivo y los registros se guardan en IndexedDB, dentro del navegador.

## Publicar en GitHub

1. Crea un repositorio y sube **el contenido de esta carpeta** a la raíz: `index.html` debe quedar en la raíz del repositorio.
2. En GitHub abre Settings → Pages, selecciona despliegue desde una rama, `main` y `/ (root)`, y guarda.
3. Abre el enlace de Pages que muestra GitHub. Desde Safari en el iPhone puedes usar Compartir → Añadir a pantalla de inicio.
4. Abre la aplicación una vez con conexión. Los archivos necesarios se almacenan para usarla después sin conexión. Comprueba ese funcionamiento antes de depender de él.

No subas bases de datos, archivos Excel ni tus copias JSON al repositorio. Este paquete contiene únicamente el programa: empieza con un año vacío. La configuración de calendario y los fichajes se pueden trasladar con una copia JSON privada.

## Copias de seguridad

- **↓ Copia** descarga una copia JSON de todos los años y datos guardados. En iPhone guárdala en Archivos o iCloud Drive. Si Safari abre el documento en vez de descargarlo, usa Compartir → Guardar en Archivos.
- **↥ Importar** permite elegir una copia, comprobar sus años y registros y confirmar la importación. Las fechas y configuraciones coincidentes se toman del archivo; los datos de otros años y fechas se conservan.
- Antes de importar se conserva el estado anterior dentro del navegador. **Recuperar estado anterior** permite deshacer la última importación; también conserva el estado que había antes de recuperar.
- La copia incluye parámetros anuales, fechas de contrato, vacaciones, calendarios, turnos de Navidad, fichajes, ausencias, notas, ajustes y referencias originales de Excel. Los resúmenes se recalculan al importar.
- No hay sincronización automática entre el ordenador y el iPhone. Exporta una copia y trasládala manualmente cuando lo necesites.
- La versión Python del ordenador puede exportar este mismo formato. La importación a SQLite desde el móvil no forma parte de esta entrega.

Los datos pertenecen al navegador, dispositivo y dirección web utilizados. Borrar los datos de Safari, cambiar de dirección/repositorio o utilizar otro navegador puede dejar la aplicación sin tus registros. La copia JSON guardada fuera del navegador permite recuperarlos. Comprueba si Safari y la aplicación añadida a inicio comparten tus registros antes de alternar entre ambas; usa la copia JSON cuando sea necesario.

El archivo JSON no está cifrado. No lo publiques. La interfaz y el código pueden ser públicos: los registros no se envían a GitHub ni se incluyen en las peticiones del sitio. La descarga del programa sí utiliza la conexión normal a GitHub Pages.

## Criterios de cálculo

Se conserva el cálculo de la versión Python: café permitido incluido y descuento del exceso; T Teletrabajo solo tarde, D Teletrabajo día entero; bloques semanales por parte mensual con arrastre; ausencias por horas desglosadas sin duplicarlas; Defunción Familiar de día completo justificada y sin recuperación; horas del parte según calendario y temporada; vacaciones proporcionales; límites trimestrales de teletrabajo. Los avisos de datos pendientes de revisión se mantienen.

Se compara automáticamente el motor JavaScript con los registros y resultados de Python antes de empaquetar. El funcionamiento real de descarga y de instalación en un iPhone debe comprobarse en el dispositivo; la entrega se verifica en el navegador de escritorio con pantalla estrecha.

Para probar el paquete en un ordenador, utiliza un servidor HTTP estático; abrir `index.html` directamente desde el explorador de archivos no permite cargar los módulos y el modo sin conexión.

Actualización 11/11/2026: perfil personal, contrato fijo/temporal, tres proyectos simultáneos con historial fechado, imputación diaria por horas y carga revisada de acuerdos Excel/PDF. Las horas anuales pactadas son informativas. Los PDF escaneados requieren OCR previo. No se verifica la firma digital del documento. Consulte la guía de actualización entregada junto al paquete.

Nuevo usuario: Configuración anual → Limpiar registros y empezar de cero. Permite todos los años o solo el seleccionado, exige confirmación y guarda el estado anterior. Se puede deshacer desde Importar → Recuperar estado anterior. Se conservan el perfil y calendario; los registros y saldos iniciales del ámbito elegido quedan a cero.


## Teletrabajo: asignación trimestral automática

En Configuración anual, el bloque Trabajo a distancia muestra los días computables de invierno y verano por mes, las horas al 100 % y el 50 % asignado a teletrabajo. Se usan las duraciones y fechas de verano del formulario y el calendario guardado. Se excluyen fines de semana, festivos, cierres de empresa/convenio, el turno de Navidad activo, vacaciones y LD registrados. Los puentes cuentan para esta asignación, aunque sigan sin generar objetivo semanal. Se respeta el periodo de contrato.

El límite de cada trimestre natural es la mitad de sus horas de calendario computables. No depende de haber fichado los días futuros. Al registrar o quitar vacaciones, LD o festivos, se recalcula automáticamente. Las vacaciones y LD todavía no registrados no pueden descontarse por fecha. T Teletrabajo sigue consumiendo solo la tarde; D Teletrabajo, el total del día fichado.

Los años existentes conservan sus límites guardados hasta pulsar Guardar configuración en el año que se desea pasar al cálculo automático. Se muestran los límites anteriores antes de activarlo y sus valores siguen conservados internamente. Los años nuevos usan el cálculo automático. Guardar un año no modifica los límites ni los fichajes de los demás. Las copias JSON conservan esta elección por año y siguen admitiendo copias anteriores.

Ejemplo: 20 + 19 + 10 días de invierno a 7:46 generan 380:34 al 100 % y 190:17 al 50 %. Las horas se muestran acumuladas por encima de 24 horas.


## Cuadrante semanal de teletrabajo

En Configuración anual, Días fijos por semana permite marcar lunes a viernes de semanas pares e impares y elegir D Teletrabajo (día completo) o T Teletrabajo (solo tarde). El ejemplo inicial marca martes, miércoles y jueves en semanas pares, y miércoles y jueves en impares. Se aplica al guardar la configuración del año; puede desactivarse. Se usa el número de semana ISO del registro mensual, sin reiniciarlo al cambiar de mes. Al crear un año se copia el cuadrante del año de origen; las modificaciones posteriores son independientes por año.

El patrón rellena las fechas sin registros o decisiones manuales. Las filas vacías de calendarios antiguos también pueden heredarlo. Los festivos, puentes, turnos de Navidad, vacaciones, LD y demás ausencias existentes tienen prioridad; se respeta el contrato. No se reemplazan fichajes, notas ni tipos de día ya guardados. Guardar un fichaje diario fija su elección, incluido Presencial, y conserva esa excepción aunque se cambie el cuadrante. La previsión no genera horas ni consumo: siguen sumándose los fichajes de tarde para T y del día completo para D.

La copia JSON incluye el cuadrante y las excepciones manuales. Las copias anteriores siguen siendo compatibles y no activan ningún patrón por sí solas.

Cada casilla del cuadrante permite elegir Presencial, T Teletrabajo (solo tarde) o D Teletrabajo (día completo). Pueden combinarse distintas modalidades en una misma semana. Los cuadrantes guardados con la modalidad única anterior conservan esa modalidad al abrirlos. Los registros diarios ya guardados se cambian desde su propio desplegable.


## Horas Sindicales

En Configuración anual se asignan las horas de cada mes en formato horas:minutos. En el fichaje diario, dentro de Ausencia justificada, se introduce salida, vuelta y el motivo Horas Sindicales. Este concepto está disponible en las sugerencias del campo Motivo y también admite escritura manual.

El intervalo cuenta como trabajo efectivo y descuenta la asignación del mes. El tiempo ya incluido en los fichajes de mañana o tarde no se añade de nuevo; solo se acredita la parte no cubierta por esos fichajes. También admite un intervalo sindical sin fichajes. No se aplica el aviso del tramo de mañana a este concepto. En días no laborables o fuera de contrato se avisa para revisar y no se acredita ni consume automáticamente. Las otras ausencias mantienen su cálculo.

Cada mes muestra Horas Sindicales con totales asignadas, descontadas y restantes. Si se supera la asignación se muestra el exceso; las horas efectivas no se recortan. No hay arrastre entre meses. Las asignaciones son propias de cada año, se conservan en las copias JSON y los años nuevos parten de cero.

Ejemplo: 15:00 asignadas y un intervalo sindical de 10:00 a 12:00 dejan 2:00 descontadas y 13:00 restantes. Si ese intervalo ya estaba dentro de una jornada fichada de 08:00 a 14:00, el total efectivo sigue siendo 6:00, sin duplicar las dos horas sindicales.
