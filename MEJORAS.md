# Mi jornada · actualización del 11 de noviembre de 2026

## Abrir la versión actualizada

- Windows: ejecutar `outputs/windows/Instalar_Mi_jornada.exe`, con Mi jornada cerrada. Elegir una carpeta nueva para conservar la instalación anterior; 
el instalador no sobrescribe una carpeta ya instalada. Ambas versiones usan los datos personales de LocalAppData/MiJornada.
- Código local: iniciar desde `presencia_local/Iniciar control horario.bat`.
- iPhone: publicar el contenido de `outputs/version_iphone/Mi_jornada_GitHub_Pages.zip` en el mismo sitio de GitHub Pages. 
Los datos del navegador se conservan al mantener la dirección. 
Tras actualizar, cerrar y volver a abrir la aplicación para activar la nueva caché. 
Exportar antes una copia JSON desde la aplicación.

## Nuevas opciones

La aplicación abre en Vista general y selecciona el mes actual. El resumen mensual es más compacto; el selector y Abrir registro destacan más. 
El registro diario incorpora una columna de semana.

En Configuración anual, introducir el usuario y seleccionar personal fijo o contratado. 
Fijo utiliza el año natural completo para vacaciones y LD; 
Contratado utiliza las fechas del bloque Vacaciones y libre disposición. Sin especificar conserva el comportamiento anterior.
Las bases de días y el método proporcional siguen siendo configurables.

En Historial de proyectos, añadir una asignación con su fecha de inicio y hasta tres nombres de proyecto. 
Para cambiar, añadir otra fila con la fecha del cambio y los proyectos vigentes a partir de ese día. 
Mantener las filas anteriores. El sistema impide retirar un proyecto o cambiar una fecha si deja imputaciones existentes sin una asignación válida.

En Editar registro, repartir las horas en formato horas:minutos. Puede quedar una parte pendiente de imputar. 
La suma no puede superar las horas trabajadas, excluyendo las justificadas. 
El registro mensual muestra un resumen por proyecto y las horas pendientes de repartir. Las copias JSON y los CSV incluyen las imputaciones.

El perfil aparece bajo el logo en escritorio; en la pantalla estrecha del iPhone se muestra sobre el contenido para facilitar su lectura.

## Acuerdo anual desde Excel o PDF

En Configuración anual, seleccionar el archivo en Cargar acuerdo anual. La lectura se realiza en el dispositivo y no envía el documento a un servidor. 
Admite Excel XLSX/XLS y CSV, y PDF con texto seleccionable. Las bibliotecas están incluidas para funcionar sin conexión.

En Excel se recomienda una tabla con Fecha, Tipo y Descripción, y para los parámetros una tabla con Concepto y Valor.
Usar fechas completas. Se detectan festivos, puentes, convenio, empresa, turnos de Navidad, horas anuales, jornadas diarias, 
inicio/fin de verano y bases de vacaciones/LD cuando el texto permite identificarlos.

En PDF la extracción es orientativa: revisar el texto extraído, fechas, tipos y parámetros. 
No interpreta automáticamente cualquier diseño de calendario, imagen o redacción. 
Los PDF escaneados requieren OCR previo o transcripción manual. 
No se verifica la firma digital. 
El documento original no se altera ni se almacena en la aplicación: conservarlo en los archivos personales; se guarda su nombre como referencia.

Revisar y corregir la propuesta, desmarcar lo que no corresponda y pulsar Llevar datos revisados a los formularios. 
Después guardar Configuración y Calendario en sus respectivos botones. 
No se reemplazan automáticamente fechas ya existentes: los duplicados se señalan para revisión. 
Las horas anuales pactadas y los textos de horario de invierno/verano son referencias informativas; no sustituyen el cálculo por calendario, temporada y fichajes.

## Conservación y comprobaciones

Se ha conservado una copia del código anterior en `outputs/antes_mejoras_2026_11_11`. No se migran ni se reescriben los fichajes existentes al abrir la actualización. 
Los días anteriores empiezan sin imputación y se pueden completar después.

Verificación: pruebas Python de cálculo y validación; comparación del motor móvil con los resultados históricos Python; 
pruebas de interfaz de ambas versiones con datos separados, incluyendo persistencia, tres proyectos, cambios fechados, límite de horas e importación. 
La pantalla móvil se verifica en navegador de escritorio a 390 px; queda por comprobar la instalación y manejo real en Safari del iPhone.


## Nuevo usuario: empezar de cero

En Configuración anual → Usuario e imputación de horas, pulsa **Limpiar registros y empezar de cero**. Elige todos los años (nuevo usuario) o solo el año seleccionado. Marca la confirmación y pulsa **Guardar copia y limpiar registros**. Puedes cancelar sin borrar nada. Se limpian fichajes, ausencias, observaciones, ajustes, imputaciones y referencias originales; el saldo inicial vuelve a cero. Se conservan el perfil, proyectos, contrato y calendario. Guarda primero los cambios del formulario que quieras conservar.

En Windows se crea antes una copia SQLite en la carpeta copias. Para restaurarla, cierra la aplicación y reemplaza la base actual por esa copia, conservando también una copia de la actual. En iPhone se guarda el estado anterior en el navegador: abre **Importar → Recuperar estado anterior** para deshacer la última limpieza. Antes de limpiar también puedes exportar una copia JSON desde el cuadro de confirmación. La copia interna se reemplaza en la próxima operación que guarde otro estado anterior; una copia JSON externa permite conservarla.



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
