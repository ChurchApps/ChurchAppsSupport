---
title: "Estados de donación"
description: "Cree estados de donación de fin de año para cada donante en B1 Admin, luego descárguelos como archivos CSV o imprímalos para enviarlos por correo con los totales deducibles de impuestos."
---

# Estados de donación

<div class="article-intro">

Al final de cada año, sus donantes necesitan un resumen de sus donaciones deducibles de impuestos para sus registros. B1 Admin facilita generar estos estados para todos los donantes a la vez, ahorrándole horas de trabajo manual.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Verifique que sus [fondos](funds.md) estén correctamente marcados como **Deducible de impuestos**: solo las donaciones a fondos deducibles aparecen en los estados
- Asegúrese de que todas las donaciones se hayan [registrado](recording-donations.md) y que las transacciones en línea se hayan [importado desde Stripe](stripe-import.md)
- Necesita el permiso **Ver resúmenes de donaciones** para abrir la página, y **Ver donaciones** para que carguen las donaciones del año; cambiar la configuración de los estados requiere **Editar configuración**

</div>

## Acceder a los estados de donación {#accessing-giving-statements}

1. En **B1 Admin**, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda) y despliegue **Donaciones**.
2. Haga clic en **Estados de donación**. Se abre la página **Estados de donación por lote**.

## Generar los estados {#generating-statements}

1. En el panel **Seleccionar año**, elija el **Año** en el menú desplegable. Puede elegir el año actual o cualquiera de los cinco años anteriores. Si su año de estados no comienza en enero (consulte [Mes de inicio del año de estados](#statement-year-start-month)), cada opción muestra el periodo completo, por ejemplo, «julio 2025 – junio 2026».
2. La página carga solo las donaciones con fecha en ese año de estados (del 1 de enero al 31 de diciembre, a menos que haya cambiado el mes de inicio), por lo que se abre rápido incluso si su iglesia tiene muchos años de historial de donaciones. Cuando elige otro año, el resumen se actualiza con las donaciones de ese año. El panel **Resumen** debajo del año muestra estadísticas de ese año, contando las mismas donaciones que incluyen los estados (las donaciones hechas solo a fondos no deducibles se omiten):
   - **Total de donantes**: el número de personas que donaron
   - **Total de donaciones**: el número de registros de donación individuales
   - **Monto total**: el monto combinado de sus donativos

## Descargar los estados {#downloading-statements}

El panel **Opciones de descarga** le ofrece dos opciones para hacer llegar los estados a sus donantes:

### Descargar como archivos CSV {#download-as-csv-files}

En **Archivos CSV individuales**, haga clic en **Descargar ZIP** (el botón muestra el número de archivos) para descargar un archivo ZIP que contiene un archivo CSV individual por cada donante. Esto resulta útil si desea enviar los estados por correo electrónico de forma individual o importarlos a otro sistema.

El ZIP se llama `giving_statements_2026.zip`. Dentro, cada archivo se llama `Apellido_Nombre_<id de persona>_2026_donations.csv` y tiene una fila por fondo al que el donante dio en cada donativo, con las columnas `amount`, `donationDate`, `fundName`, `method`, `methodDetails` y `memo`. Las notas internas no se incluyen. Los donativos anónimos no tienen donante y no están en el ZIP.

### Imprimir todos los estados {#print-all-statements}

En **Estados imprimibles**, haga clic en **Imprimir todos** (el botón muestra el número de estados) para abrir en su navegador una vista imprimible del estado de cada donante para el año seleccionado. Mientras carga, verá «Cargando estados...»; luego haga clic en **Imprimir** en la esquina superior derecha (o use la función de impresión de su navegador) para enviarlos a una impresora, o en **Cerrar** para volver. Cada estado comienza en una página nueva para que estén listos para doblar y enviar por correo, y los estados están ordenados por el apellido del donante y luego por el nombre. Cuando se cierra el cuadro de diálogo de impresión, la página vuelve sola a Estados de donación.

Si ha subido un **Logotipo para fondo claro** en [Sitio web > Apariencia](../website/appearance.md), se imprime centrado en la parte superior de cada estado, encima del título del estado. Esto aplica a **Imprimir todos**, al estado de un solo donante impreso desde su registro, y a los estados que los miembros imprimen por sí mismos desde la página de **Donaciones** de B1.church.

:::tip
Genere sus estados a principios de enero, mientras sus registros aún están frescos. Verifique dos veces que sus fondos estén correctamente marcados como deducibles de impuestos antes de generar los estados: solo se incluyen las donaciones a fondos deducibles.
:::

:::info
Los estados de donación solo incluyen donaciones asignadas a fondos que tienen activada la configuración **Deducible de impuestos**. Si un fondo no está marcado como deducible de impuestos, sus donaciones no aparecerán en el estado. Puede administrar esta configuración en la página de [Fondos](funds.md).
:::

## Qué contiene un estado {#whats-on-a-statement}

Cada estado (ya sea de **Imprimir todos**, el **Estado** de un solo donante en su [registro de persona](person-giving.md#the-giving-view), o el que un miembro imprime en B1.church) usa el mismo diseño:

1. El logotipo de su iglesia (si se subió) y el título **Estado anual de donaciones 2026**, la línea del periodo («Periodo: 1 ene - 31 dic 2026», o las fechas exactas para un año de estados que no comienza en enero) y la fecha y hora de emisión.
2. **Información del donante**: el nombre, la dirección, el teléfono móvil, el correo electrónico y el **Número de donante** del donante, cuando lo tiene, junto a **Organización**, el nombre y la dirección de su iglesia (o la **Dirección de la organización** y el **ID fiscal** de la configuración de estados).
3. Para los formatos de Canadá, Australia y Nueva Zelanda, el bloque del recibo oficial.
4. **Resumen del estado**: la cifra de **Total de contribuciones** y una tabla de **Desglose por fondo** con el total dado a cada fondo.
5. **Detalles de las contribuciones**: cada donativo con su **Fecha**, **Método**, **Fondo**, **Memo** (solo cuando al menos un donativo lo tiene) y **Monto**, terminando con una fila de **Total de contribuciones**.
6. **Progreso de promesas**: solo para donantes con una promesa de una [campaña](campaigns.md) o donativos a un fondo de campaña: cada **Campaña** con el monto **Prometido**, el monto **Entregado** y el **Estado** de la promesa.
7. Una **Nota** que indica que el estado resume las contribuciones recibidas durante el año, el aviso fiscal, y su **Nota de donación** si la ha configurado.

Un donativo que fue solo a fondos no deducibles se omite por completo. Un donativo dividido entre un fondo deducible y uno no deducible aparece con ambas líneas, y en los formatos de países la parte no deducible se informa por separado como «Donativos no elegibles para un recibo fiscal».

## Configuración de los estados {#statement-settings}

Haga clic en **Formato del estado** en la parte superior de la página de Estados de donación, o vaya a **Configuración** y haga clic en editar en la sección **Donaciones**. Los campos del estado están en **Cuotas y estados**. Haga clic en **Guardar** cuando termine. Esta configuración se aplica a **Imprimir todos**, al estado de un solo donante impreso desde su registro, a los recibos de una sola donación y a los estados que los miembros imprimen desde B1.church.

### ID fiscal y dirección de la organización {#tax-id-and-organization-address}

En el formato **Estándar**, complete el **ID fiscal** (su EIN u otro número fiscal) y la **Dirección de la organización** para imprimirlos en cada estado y recibo:

- La **Dirección de la organización** reemplaza la dirección de la iglesia de su perfil en el cuadro de Organización en la parte superior del estado. Déjela en blanco para seguir usando la dirección del perfil de la iglesia.
- El **ID fiscal** se imprime debajo de la dirección como «ID fiscal: ...». Si lo deja en blanco, no se imprime ninguna línea de ID fiscal.

Para los formatos de Canadá, Australia y Nueva Zelanda, el mismo cuadro lleva la etiqueta del número de registro de su país, y ambos valores se imprimen en el bloque del recibo oficial (vea más abajo).

### Aviso fiscal {#tax-disclaimer}

Cada estado termina con una frase estándar que indica que su iglesia es una organización sin fines de lucro registrada y que no se entregaron bienes ni servicios a cambio de los donativos, salvo beneficios religiosos intangibles. Para usar su propia redacción, escríbala en **Aviso fiscal**. Su texto reemplaza la frase estándar en los estados y recibos. Escriba `{churchName}` donde desee que aparezca el nombre de su iglesia. Deje el cuadro en blanco para mantener la redacción estándar.

El aviso se imprime como texto sin formato, y se conservan los saltos de línea. En un recibo de una sola donación sigue la misma regla que la frase estándar: se omite cuando cualquier parte del donativo fue a un fondo que no es deducible de impuestos.

### Mes de inicio del año de estados {#statement-year-start-month}

Si su año fiscal no sigue el calendario, configure **El año de estados comienza en** con su primer mes, por ejemplo **julio** para un año de julio a junio. Comienza en **enero**, y las iglesias que lo dejan así no ven ningún cambio.

Con otro mes elegido:

- Un año de estados se nombra por el año en que comienza. Con un inicio en julio, «2025» abarca del 1 de julio de 2025 al 30 de junio de 2026, y se muestra como «2025–2026».
- El título del estado dice «Estado anual de donaciones 2025–2026» y la línea del periodo muestra las fechas exactas, como «Periodo: 1 jul 2025 - 30 jun 2026».
- La lista de **Año** de esta página, los botones de año en la vista de donaciones de una persona en **Personas**, la lista de **Historial de donaciones de miembros** y el historial y los estados de los miembros en B1.church usan todos estos años de estados.

Los recibos de una sola donación no se ven afectados, ya que cubren un solo donativo.

## Números de donante en los estados {#donor-numbers-on-statements}

Si una persona tiene un **Número de donante** en su [registro de persona](../people/adding-people.md), se imprime debajo de su nombre y dirección como «Número de donante: ...» en su estado, en **Imprimir todos** y en los recibos de una sola donación. Los miembros también lo ven en los estados que imprimen desde B1.church. Las personas sin número de donante se imprimen como antes.

## Memos de donación en los estados {#gift-memos-on-statements}

Cada estado enumera cada donativo con su fecha, método, fondo y monto. Cuando al menos un donativo de un estado tiene un **Memo**, se añade una columna **Memo** después del fondo para que el donante vea para qué fue cada donativo. Los estados sin memos conservan el diseño de cuatro columnas. Las **Notas** de un donativo son internas y nunca aparecen en un estado. Los archivos CSV del ZIP incluyen el memo como su última columna.

Para que un propósito aparezca en el estado, introdúzcalo como **Memo** del donativo al [registrar la donación](recording-donations.md), o asígnele su propio [fondo](funds.md) si desea que se totalice por separado.

## Ofrendas en especie en los estados de cuenta {#in-kind-gifts}

Una ofrenda en especie [registrada sin monto](recording-donations.md#in-kind-gifts) aparece con su artículo en la columna **Method** ("In-Kind - Upright piano") y con la columna **Amount** vacía. No suma nada a **Total Contributions**, y un fondo que solo recibió ofrendas de este tipo se omite del **Fund Breakdown**. Los recibos de una sola ofrenda y el estado de cuenta que un miembro imprime en B1.church funcionan igual. En los archivos CSV del ZIP, el monto es 0 y el artículo está en la columna `methodDetails`. Una ofrenda en especie registrada con monto imprime ese monto y cuenta en los totales.

## Formatos de recibo para Canadá, Australia y Nueva Zelanda {#receipt-formats-for-canada-australia-and-new-zealand}

Las iglesias fuera de Estados Unidos pueden cambiar el estado al formato oficial de recibo de su país. Abra la [configuración de los estados](#statement-settings) y configure **Formato del estado** (que comienza en **Estándar**) como **Canadá - recibo oficial de la CRA**, **Australia** o **Nueva Zelanda**. Luego complete los campos de ese formato: su número de registro (**Número de registro de la CRA**, **ABN** o **Número de registro de organización benéfica de NZ**), la **Dirección de la organización**, el **Nombre del firmante autorizado** y, para Canadá, la **Ciudad de emisión**. Haga clic en **Guardar**.

Los estados incluyen entonces la redacción que espera su autoridad fiscal (en Canadá, «Recibo oficial para fines del impuesto sobre la renta» con la referencia de la CRA), un número de recibo con el formato `YEAR-DONORID`, el monto elegible contado solo de los fondos deducibles de impuestos, y una línea separada para cualquier donativo a fondos no deducibles. Los donantes ven el mismo bloque de recibo cuando imprimen su propio estado desde B1.church.

## Lo que ven los miembros en B1.church {#what-members-see-in-b1church}

La misma sección de configuración de **Donaciones** controla lo que los miembros ven en su propia página de donaciones en B1.church:

- **Historial de donaciones de miembros** determina qué años pueden ver los miembros. **Todos los años** es la opción predeterminada. **Hasta 2025** (o cualquier otro año, que se muestra como **Hasta 2025–2026** cuando su [año de estados](#statement-year-start-month) no comienza en enero) se detiene en ese año, de modo que los miembros no pueden ver ni imprimir un año posterior hasta que usted lo permita. Úselo para retener el año actual mientras termina las correcciones y reembolsos. **Oculto** elimina por completo el historial de donaciones, los totales anuales y la impresión de estados. Los miembros pueden seguir donando.
- **Nota de donación** es un breve mensaje que se muestra en la página de donaciones del miembro y en su historial, y que se imprime al final de cada estado de donación, incluidos los estados que imprime desde aquí. Úselo para cosas como su política de reembolsos.

Estas configuraciones solo cambian lo que ven los miembros. Usted puede seguir imprimiendo cualquier año desde esta página.

## Próximos pasos {#next-steps}

Si necesita revisar los detalles de las donaciones antes de generar los estados, visite la página de [Informes de donaciones](donation-reports.md) o revise los [lotes](batches.md) individuales. Para imprimir o reimprimir el estado de un solo donante, abra su registro y use **Estado** en la vista de donaciones; consulte [Donaciones en el registro de una persona](person-giving.md). Todas las opciones de configuración de los estados también aparecen en la [Referencia de configuración de donaciones](giving-settings.md#statement-fields).
