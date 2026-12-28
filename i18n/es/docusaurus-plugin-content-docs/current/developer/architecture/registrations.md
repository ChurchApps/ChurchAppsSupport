---
title: "Inscripciones a eventos"
description: "Cómo funcionan las inscripciones a eventos en B1 Admin y B1App: tipos de asistentes, depósitos, complementos de pago, códigos de descuento, pagos por la pasarela o sin conexión, reembolsos, promoción desde lista de espera y cancelación."
---

# Inscripciones a eventos

<div class="article-intro">

La inscripción nativa a eventos vive en el módulo de contenido y, desde la ola de inscripciones pagadas, incluye un modelo comercial completo: tipos de asistente con precio, selecciones complementarias con precio, códigos de descuento, pagos a través de la pasarela de donaciones existente de la iglesia, pagos sin conexión registrados por el personal, reembolsos y una lista de espera controlada por estados. La ruta del dinero reutiliza deliberadamente la pila de donaciones: el controlador de inscripciones cobra a través de la misma abstracción `GatewayService` / `IGatewayProvider` documentada en [Donaciones](./giving.md), de modo que ningún dato de tarjeta ni conocimiento del SDK de la pasarela vive en el módulo de contenido. Esta página describe el modelo de datos, las reglas de precio y capacidad, y los flujos de inscripción, pago, reembolso, lista de espera y cancelación.

</div>

## Descripción general

```
┌──────────────────────────────┐            ┌─────────────────────────────────────────────┐
│ B1App (portal de miembros)   │            │ Api — módulo de contenido                   │
│  asistente de inscripción ·  │   HTTPS    │  RegistrationController                     │
│  Mis inscripciones           │ ─────────▶ │   /content/registrations                    │
├──────────────────────────────┤            │  RegistrationPricingHelper (precio servidor)│
│ B1Admin (personal)           │            │  RegistrationHelper (correos)               │
│  configuración de inscripción│            └───────────────┬─────────────────────────────┘
│  · lista · exportación CSV   │                            │ processCharge
└──────────────────────────────┘                            ▼
                                            ┌─────────────────────────────────────────────┐
                                            │ abstracción de pasarela compartida (giving) │
                                            │  GatewayService → IGatewayProvider          │
                                            │  Stripe · PayPal · Kingdom Funding          │
                                            └─────────────────────────────────────────────┘
```

Tres reglas se cumplen en toda la pila:

1. **El servidor define el precio.** Los clientes envían IDs de tipo, IDs de selección y cantidades; `RegistrationPricingHelper.computeTotal()` calcula el total en el servidor, y los cupones se revalidan al momento del cobro. Nunca se confía en un monto enviado por el cliente.
2. **La capacidad se aplica de forma atómica al insertar.** Cada inserción limitada por capacidad coloca el conteo dentro de la propia sentencia `INSERT … SELECT … FROM dual WHERE …`, de modo que dos inscripciones simultáneas no pueden ocupar ambas el último lugar. La capacidad del evento cuenta **personas**, no inscripciones. Los conteos se derivan del estado (`pending`/`confirmed`) y nunca se almacenan.
3. **Los pagos viajan por las mismas vías de donaciones.** `RegistrationController` llama al `GatewayService.processCharge` compartido con la pasarela configurada por la iglesia: la misma abstracción de proveedores, el mismo modelo de tokenización y el mismo manejo de SCA que las donaciones.

## Modelo de datos (`Api/src/modules/content`)

Los modelos están en `models/Registration.ts`; los mapeos de tablas en `db/DatabaseTypes.ts`; un repositorio por tabla en `repositories/`.

| Tabla | Significado | Campos clave |
|-------|-------------|--------------|
| `registrations` | Una inscripción (un hogar o grupo para un evento) | eventId, personId, householdId, **status** (`pending` / `confirmed` / `waitlisted` / `cancelled`), totalAmount, amountPaid, couponId, waitlistNotifiedDate, registeredDate, cancelledDate |
| `registrationMembers` | Un asistente dentro de una inscripción | registrationId, personId, firstName, lastName, **registrationTypeId** |
| `registrationTypes` | Tipos de asistente por evento (por ejemplo, Adulto / Niño) | eventId, name, description, **price**, **depositAmount** (anulable; se cobra por asistente al pagar en lugar del precio), **capacity**, minAgeYears, maxAgeYears, formId, sort, active |
| `registrationSelections` | Opciones complementarias con nombre y precio (por ejemplo, camiseta) | eventId, name, description, **price**, **capacity**, **maxQuantity** (límite por inscripción), sort, active |
| `registrationSelectionChoices` | Cantidad de una selección elegida por una inscripción o miembro | registrationId, registrationMemberId, selectionId, **quantity** |
| `registrationPayments` | El libro de pagos: una fila por cada movimiento de dinero en una inscripción | registrationId, gatewayId, provider, transactionId, method, amount, currency, **kind** (`charge` en línea / `payment` registrado por el personal sin conexión / `refund`), **status** (`succeeded`, o `pending` mientras un reembolso de la pasarela está en curso), personId |
| `registrationCoupons` | Códigos de descuento por evento | eventId, code, **discountType** (`percent` / `amount`), **value**, startDate, endDate, **minMembers**, **maxUses**, active |

La configuración de inscripciones vive en la fila de `events`: `registrationEnabled`, `capacity`, `registrationOpenDate` / `registrationCloseDate`, `formId`, `waitlistEnabled`, **`allowSelfCancel`** (bit, predeterminado 1), **`allowPayLater`** (bit, predeterminado 0) y **`confirmationMessage`** (VARCHAR(2000) anulable, texto sin formato). Los tres últimos llegaron en noviembre de 2026, junto con `registrationTypes.depositAmount` (decimal anulable) y un campo de texto libre no relacionado `location` en los eventos.

Notas:

- **No hay tabla de lista de espera.** Las inscripciones en lista de espera son filas de `registrations` con `status = 'waitlisted'`; todo el ciclo de vida de la lista de espera son transiciones de estado en esa única tabla.
- **Sin contadores almacenados.** Los conteos de "vendidos" / "usados" (capacidad del evento, capacidad por tipo, capacidad por selección, usos de cupones) se calculan con subconsultas correlacionadas sobre filas cuyo estado está en `('pending','confirmed')` (`RegistrationTypeRepo.loadActiveWithUsage`, `RegistrationRepo.countActiveForEvent` / `countActiveForCoupon`). Por eso, cancelar una inscripción libera capacidad sin ninguna contabilidad adicional.
- Los precios son columnas decimales convertidas con `Number()` dentro del helper de precios.
- **`amountPaid` es el neto del libro de pagos.** Los cargos y los pagos sin conexión lo aumentan, los reembolsos lo reducen, y el saldo pendiente es siempre `totalAmount − amountPaid` (`RegistrationPaymentHelper.balanceDue`). Los reembolsos nunca cambian el `status`.

## Superficie REST

Todo está bajo `/content/registrations` (`controllers/RegistrationController.ts`), protegido por `Permissions.registrations` (`view` / `edit`):

| Ruta | Acceso | Propósito |
|------|--------|-----------|
| `POST /register` | anónimo | Envío completo: invitado, miembro o Agregar asistente del personal; precio en el servidor, verificaciones de capacidad, cargo opcional |
| `GET /types/event/:eventId`, `GET /selections/event/:eventId` | público | Tipos/selecciones con `used` / `remainingCapacity` derivados para el asistente |
| `POST /types`, `DELETE /types/:id` (igual para `/selections`, `/coupons`) | `registrations.edit` | CRUD de configuración para el personal |
| `POST /coupons/validate` | público | Validación en línea del código de descuento durante el asistente |
| `GET /coupons/event/:eventId` | personal | Cupones con conteos de usos |
| `GET /event/:eventId` · `GET /event/:eventId/count` | personal · público | Lista; `{ count }`, el número de personas en inscripciones activas, para mostrar la capacidad |
| `GET /event/:eventId/household` | autenticado | `{ personIds }`: cuáles de los miembros del propio hogar del solicitante ya están en una inscripción activa del evento (impulsa las marcas **Ya inscrito** del asistente) |
| `POST /event/:eventId/balance-reminders` | `registrations.edit` | Envía correos a cada inscrito activo que debe dinero; devuelve `{ sent }` |
| `GET /person/:personId` · `GET /:id` · `GET /payments/:registrationId` | autenticado | Mis inscripciones, detalle, historial de pagos |
| `PUT /:id` | propietario/personal | Edición posterior al envío: reemplaza miembros y elecciones de selección con verificaciones de capacidad atómicas nuevas (409 `status: "full"` cuando la edición agrega personas por encima de la capacidad del evento), recalcula `totalAmount`; nunca cobra ni reembolsa automáticamente. Un cuerpo que solo trae `formSubmissionId` o `notes` no vuelve a calcular el precio (lo usa **Responder preguntas**) |
| `POST /:id/pay` | propietario/personal | "Completar pago": cobra `totalAmount − amountPaid` (409 mientras esté `waitlisted`), confirma una inscripción `pending` una vez pagada por completo |
| `POST /:id/payments` | `registrations.edit` | Registrar un pago sin conexión (`cash` / `check` / `other`) |
| `POST /:id/refunds` | `registrations.edit` | Registrar un reembolso sin conexión (sin llamar a la pasarela) |
| `POST /payments/:paymentId/refund` | `registrations.edit` | Reembolso total o parcial de un cargo en línea a través de la pasarela |
| `POST /:id/promote` | personal | Promoción manual desde la lista de espera |
| `POST /:id/cancel` | propietario/personal | Cancelar; el propietario recibe 403 cuando `allowSelfCancel` del evento está desactivado; dispara la promoción automática desde la lista de espera |
| `POST /:id/restore` | `registrations.edit` | Restaurar una inscripción cancelada con nuevas verificaciones de capacidad, tipo, cupón y duplicados |
| `DELETE /:id` | `registrations.edit` | Eliminación definitiva; 409 `registration-has-payments` si existe alguna fila en el libro; dispara la promoción automática desde la lista de espera |

**Los asistentes duplicados se bloquean en el servidor.** `register` (para envíos que no son de invitados), `PUT /:id` y `restore` llaman a `RegistrationRepo.loadRegisteredPersonIds` para el titular y para cada `personId` de miembro vinculado, y rechazan con 409 `already-registered` (y los `personIds` infractores) si alguno ya está en otra inscripción activa del evento. Esto también aplica a Agregar asistente del personal. Cada inscripción creada emite un webhook `registration.created` mediante `WebhookDispatcher`, y cada cancelación real emite `registration.cancelled` (consulte [Cancelación, restauración y eliminación](#cancellation-restore-and-delete)).

## Precio y códigos de descuento

`helpers/RegistrationPricingHelper.ts` es la única autoridad de cálculo monetario:

- `computeTotal()` suma el precio del tipo de cada miembro más el `precio × cantidad` de cada elección de selección.
- `validateCoupon()` verifica que esté activo, la ventana de fechas (`startDate`/`endDate`), `minMembers` frente al tamaño enviado de la inscripción, y `maxUses` frente al conteo de canjes derivado del estado.
- `applyDiscount()`: `percent` resta `total × value/100`; `amount` resta `value`; ambos se truncan en cero.
- `computeDueNow()`: lo que el pago cobra hoy. Es la misma suma que `computeTotal()`, pero con el precio de cada tipo reemplazado por su depósito (`depositFor()` devuelve el depósito solo cuando es mayor que cero y menor que el precio), las selecciones a precio completo, y limitado al total con descuento. `isValidDeposit()` respalda `POST /types`, que rechaza con 400 un depósito igual o menor que cero, o mayor que el precio.

El asistente llama a `POST /coupons/validate` para dar retroalimentación en línea, pero `register` vuelve a validar y a aplicar el cupón en el servidor: el total que muestra el cliente es solo orientativo.

## El modismo atómico de capacidad

Cada inserción limitada por capacidad hace que la verificación de capacidad forme parte del propio `INSERT`. La capacidad del evento cuenta personas: cada fila de asistente, más el titular de la inscripción cuando ninguna fila podría ser esa persona (`helpers/registrationPeople.ts`, con la misma regla en SQL en `RegistrationRepo`). Las filas de asistentes se guardan en la misma `withChurchTransaction` que la inscripción, porque forman el conteo con el que se compara la siguiente inscripción. A nivel de evento (`RegistrationRepo.atomicInsertWithCapacityCheck`):

```sql
INSERT INTO registrations (id, churchId, eventId, ...)
  SELECT ?, ?, ?, ...
  FROM dual
  WHERE (…people on the event's pending and confirmed registrations…) + ? <= ?  -- party size, capacity
```

Cero filas afectadas significa que todo el grupo no cabe. Un evento que ya está por encima de la capacidad mantiene a todos los que tiene y no admite a nadie nuevo hasta que el conteo baje. El mismo modismo protege las inserciones por tipo (`RegistrationMemberRepo.atomicInsertWithTypeCapacity`, que cuenta los miembros unidos a inscripciones activas) y las cantidades por selección (`RegistrationSelectionChoiceRepo.atomicInsertWithCapacityCheck`, con `COALESCE(SUM(quantity),0) + ? <= capacity`). Cuando la inserción de cualquier miembro o selección falla a mitad de una inscripción, el controlador revierte la inscripción parcial con `deleteCascade()` e informa qué tipo o selección se agotó.

## Flujo de pago {#payment-flow}

`processRegistrationCharge` en el controlador es el único lugar donde las inscripciones tocan el dinero, y es un cliente ligero de la pila de donaciones:

```
RegistrationController ─▶ RepoManager.getRepos("giving").gateway
                       ─▶ GatewayService.getGatewayForChurch(churchId, …)
                       ─▶ GatewayService.processCharge(gateway, chargeData)
                             └▶ IGatewayProvider.processCharge  (Stripe / PayPal / Kingdom Funding)
```

La tokenización ocurre en el navegador exactamente como en las donaciones (vea [Donaciones](./giving.md)): el asistente reutiliza el registro de proveedores de pago de apphelper, de modo que los miembros con sesión iniciada pueden pagar con tarjetas guardadas, y los invitados tokenizan una tarjeta nueva. El controlador replica las particularidades de proveedor de `DonateController` (identificadores de método de pago `pm-{id}` de Kingdom Funding, y las respuestas `requires_action` de SCA de Stripe que se devuelven al cliente sin registrar un pago). Un cargo exitoso escribe una fila en `registrationPayments` (tipo `charge`), incrementa `amountPaid` y confirma la inscripción.

**Cada pago se abona una sola vez.** El cargo se etiqueta con el id de la inscripción y su tipo (`signup` o `balance`) y se envía con una clave de idempotencia. `RegistrationCreditHelper.credit` luego reclama una fila del libro mayor por `transactionId`, de modo que lo que llegue primero, la respuesta del pago o el webhook de la pasarela, abona la inscripción, y el otro no hace nada. Así también se completa el registro de un pago que requirió 3-D Secure, o cuyo navegador se cerró demasiado pronto. Un reclamo que queda sin terminar durante 2 minutos puede ser tomado por otro.

`pay` mantiene una reserva mientras cobra: un segundo intento recibe un 409 ("Another payment on this registration is in progress"), y un pago que ya se usó en otro lugar también se rechaza con un 409. La moneda siempre viene de la pasarela de la iglesia, nunca de la solicitud.

Ambos puntos de entrada pasan por la misma ruta de código: `register` (pagar al inscribirse) y `pay` (pago del saldo / completar la lista de espera). Al inscribirse, `register` cobra `computeDueNow()`, no el total completo, así que una inscripción con tipos de depósito se confirma con un saldo aún pendiente; `pay` cobra después lo que quede del saldo.

`register` omite el cargo en tres casos y guarda la inscripción como `pending` con `amountPaid = 0`, dejando el total completo como saldo pendiente:

- **Agregar asistente desde el personal.** El cuerpo trae un `personId` que no es el del usuario que llama, sin `guestInfo`, y quien llama tiene `registrations.edit` en esa iglesia. La persona debe existir (de lo contrario, 404), se omite el filtro de miembros del hogar y no se cobra ninguna tarjeta.
- **Sin pasarela.** La iglesia no tiene pasarela de donaciones (`hasGateway` verifica `gateway.loadAll`). El paso de pago de B1App muestra **Inscribirse y pagar después** en lugar de un formulario de tarjeta.
- **Pagar después.** El cuerpo envía `payLater: true` y el `allowPayLater` del evento está activado. Con pasarela y `allowPayLater` desactivado, `payLater` se rechaza con 400. B1App muestra el botón **Inscribirse y pagar después** junto al formulario de tarjeta solo cuando `allowPayLater` está activado.

Los cargos fallidos se cuentan en `AnonymousRateLimiter` (15 por hora, por inicio de sesión para los miembros de la iglesia y por dirección IP para los invitados). Pasado el límite, `register` revierte la nueva inscripción y devuelve 429, y `/:id/pay` devuelve 429 para cualquiera sin `registrations.edit`. Quien llama con sesión iniciada en otra iglesia cuenta como invitado, y solo se puede cobrar un método de pago que la persona que llama posee o acaba de ingresar.

Las inscripciones de invitados (sin `au.id`, o con sesión iniciada en otra iglesia) con precio deben incluir un `captchaPass` de `POST /giving/donate/captcha-verify`. `CaptchaPass.verify` (ahora en `shared/helpers`) se ejecuta justo antes del cargo, así que las inscripciones en lista de espera y las gratuitas no se ven afectadas. Cuando `CAPTCHA_ENFORCE=true` y el pase falta o no es válido, la nueva inscripción se revierte con `deleteCascade()` y la llamada devuelve 403. El `RegistrationPaymentForm` de B1App muestra la casilla de reCAPTCHA a los invitados y envía el pase tanto con el guardado de la tarjeta como con la inscripción.

## Pagos sin conexión y reembolsos

Los movimientos de dinero del personal fuera del pago de inscripción pasan por tres rutas con `registrations.edit`. `RegistrationPaymentHelper` contiene el cálculo, de modo que el controlador y `registrationCommerce.ts` de B1Admin coincidan en lo que está permitido.

- **Pago sin conexión** (`POST /:id/payments`, cuerpo `{ amount, method, checkNumber? }`). `method` es `cash`, `check` u `other`; el número de cheque se guarda en `transactionId`. El monto debe ser positivo, tener como máximo dos decimales y no superar el saldo pendiente (nunca se registra un pago excedente). Se rechaza para inscripciones `cancelled` y `waitlisted`. Escribe una fila con `kind: "payment"` y aplica `statusAfterPayment()`, de modo que una inscripción `pending` pasa a `confirmed` cuando queda pagada por completo.
- **Reembolso sin conexión** (`POST /:id/refunds`). Mismo cuerpo; limitado a `amountPaid`; escribe una fila con `kind: "refund"` sin llamar a la pasarela.
- **Reembolso por la pasarela** (`POST /payments/:paymentId/refund`, cuerpo `{ amount }`). Solo para un cargo en línea (`isGatewayPayment`: no es un reembolso, tiene `provider` y `transactionId`, y está `succeeded`). El monto está limitado por `refundableForPayment()`: el cargo menos los reembolsos anteriores contra el mismo `transactionId`, y nunca más que el `amountPaid` neto. El controlador busca la pasarela de la iglesia para ese proveedor que `GatewayService.supportsRefund()`, reserva de forma atómica una fila de reembolso `pending` (`reservePendingRefund`, que además bloquea un segundo reembolso en curso durante 15 minutos), y luego llama a la misma ruta `GatewayService.refundDonation` que usan las donaciones, con un monto y una clave de idempotencia `registration-refund-{rowId}`. Si falla, la fila reservada se elimina y no se registra nada; si tiene éxito, la fila se marca como `succeeded` y `amountPaid` se reduce con un reintento de comparación y asignación (`updatePaidIfUnchanged`).

Las tres rutas rechazan con 409 una fila idéntica registrada de nuevo dentro de 60 segundos (envío doble), actualizan `amountPaid` con comparación y asignación, y devuelven la inscripción junto con sus pagos actualizados. Los reembolsos nunca cambian el `status`. El manejador `charge.refunded` del webhook de donaciones nunca escribe en `registrationPayments`, así que un reembolso de inscripción no puede registrarse dos veces.

## Correos y recordatorios de saldo

`RegistrationHelper` envía todos los correos de inscripción a través de `TransactionalEmailHelper`:

- **Confirmación** (`sendConfirmationEmail`) al inscribirse, incluidas las inscripciones en lista de espera. Cuando el evento tiene un `confirmationMessage`, `confirmationMessageHtml()` lo añade con escape HTML y con los saltos de línea convertidos en `<br>`, excepto en las inscripciones `waitlisted`. El mensaje se omite en las respuestas públicas anónimas de eventos.
- **Recordatorio de saldo** (`sendBalanceReminderEmail`) desde `POST /event/:eventId/balance-reminders`. Los destinatarios son inscripciones `pending` o `confirmed` con un `personId` y un saldo positivo; el correo de la persona se carga a través de la pasarela de membresía, y se omite a quienes no tienen uno. El correo muestra el total, lo pagado y el saldo en la moneda de la iglesia, y enlaza a Mis inscripciones (`/mobile/registrations` en el sitio B1 de la iglesia). Nada registra que se envió un recordatorio; la respuesta es `{ sent }`.
- **Cancelación** (`sendCancellationEmail`) al cancelar, y **disponibilidad en lista de espera** al promover (más abajo).

## Cancelación, restauración y eliminación {#cancellation-restore-and-delete}

- **Cancelar** (`POST /:id/cancel`). Lo puede hacer el titular o el personal con `registrations.edit`; a un titular se le rechaza con 403 cuando `allowSelfCancel` del evento es `false`. Las filas ya canceladas devuelven 400, así que la transición ocurre una sola vez: el estado pasa a `cancelled`, se establece `cancelledDate`, se emite `registration.cancelled` mediante `WebhookDispatcher` con la misma forma que `registration.created` (también expuesto como el disparador de flujo de trabajo "Evento · Inscripción cancelada" en `EventTriggerHelper`), se envía el correo de cancelación y las inscripciones en lista de espera se promueven a los lugares liberados. Las filas de pago se conservan.
- **Restaurar** (`POST /:id/restore`, `registrations.edit`). Solo desde `cancelled`. Verifica, en orden: que ninguna persona de la inscripción esté en otra inscripción activa (409 `already-registered`); la capacidad del evento mediante `RegistrationRepo.restoreWithCapacityCheck`, una actualización atómica con el mismo estilo que el modismo de inserción (409 `event-full`); y luego la capacidad por tipo y el `maxUses` del cupón, deshaciendo la restauración con 409 `type-full` o `coupon-max-uses` si alguno quedó excedido. El estado restaurado es `pending` cuando se debe un saldo y `confirmed` en caso contrario, y se borra `cancelledDate`. Restaurar no promueve ni envía correos.
- **Eliminar** (`DELETE /:id`, `registrations.edit`). Se rechaza con 409 `registration-has-payments` cuando la inscripción tiene filas en `registrationPayments`, para que el libro nunca se borre; el personal cancela en su lugar. En otro caso, `deleteCascade()` y la promoción desde la lista de espera.

## Ciclo de vida de la lista de espera

Cuando el evento no tiene lugar para todo el grupo y su bandera `waitlistEnabled` está activada, `register` guarda el grupo como `waitlisted` (omitiendo las verificaciones de capacidad) y envía el correo de confirmación normal, marcado como lugar en lista de espera. La promoción ocurre en `cancel`, `delete`, una edición que elimina personas y el endpoint `promote` del personal; todas desembocan en `RegistrationRepo.promoteFromWaitlist`, que toma la inscripción que más tiempo lleva esperando y que cabe, y la cambia de forma atómica. Las cancelaciones, eliminaciones y ediciones que quitan personas siguen promoviendo hasta que hayan entrado tantas personas como salieron:

```sql
UPDATE registrations SET status='pending', waitlistNotifiedDate=NOW()
  WHERE id=? AND status='waitlisted'
    AND (…people on active registrations, plus this one…) <= ?
```

La guarda `status='waitlisted'` impide que promociones concurrentes promuevan dos veces la misma fila, y la subconsulta de capacidad impide que una promoción sobrevenda. Las filas promovidas pasan a `pending`, no a `confirmed`, porque todavía puede deberse un saldo; `RegistrationHelper.sendWaitlistAvailabilityEmail` avisa al inscrito que se liberó su lugar y, cuando `totalAmount − amountPaid > 0`, enlaza a la página `/mobile/registrations` de B1 de la iglesia (Mis inscripciones), construida a partir de `B1AppRoot` y el subdominio de la iglesia. Al pagar (o si no hay saldo), se confirma la inscripción.

:::info
Aumentar la capacidad no promueve automáticamente por sí solo: el personal usa la acción Promover de la lista después de aumentar la capacidad. Las cancelaciones y eliminaciones promueven automáticamente.
:::

## Superficies de cliente

- **Asistente de B1App**: un único hook compartido, `B1App/src/components/registration/useEventRegistration.ts`, impulsa tanto el componente del sitio web (`components/registration/EventRegister.tsx`) como la pantalla del portal móvil (`app/[sdSlug]/mobile/components/screens/EventRegisterPage.tsx`) a través de los pasos `info → members → selections → questions → payment → confirm` (los pasos intermedios solo se muestran cuando el evento tiene selecciones, un formulario adjunto o un total distinto de cero). Para un usuario con sesión iniciada, el hook llama a `GET /event/:eventId/household` y marca a los miembros del hogar que ya están inscritos (no se pueden seleccionar, y el paso de información no deja continuar si el propio usuario lo está). Al marcar a un miembro del hogar, se preselecciona el primer tipo cuyo rango `minAgeYears`/`maxAgeYears` coincide con su fecha de nacimiento; los tipos sin rango nunca se preseleccionan automáticamente. Los pasos de información y de miembros muestran selectores por tipo de asistente con capacidad restante en tiempo real y estados de agotado. El hook también calcula `dueNow` con la misma regla de depósito que el servidor. El pago (`RegistrationPaymentForm.tsx`) muestra el resumen del pedido, **Pagar hoy** / **Saldo pendiente para después** cuando `dueNow` es menor que el total, la entrada del código de descuento y, para los miembros con sesión iniciada, los métodos de pago guardados mediante el registro de proveedores de apphelper, mientras que los invitados tokenizan una tarjeta nueva; la tarjeta se cobra por `dueNow`. Cuando `allowPayLater` del evento está activado, un botón **Inscribirse y pagar después** envía con `payLater: true`. La pantalla móvil **Registrations** (`screens/RegistrationsPage.tsx`) es Mis inscripciones: estado, saldo pendiente, Completar pago (`POST /:id/pay`), Editar (`PUT /:id`: contacto, tipos de miembro, cantidades de selección), **Responder preguntas** (visible cuando el evento tiene un `formId` y la inscripción no tiene `formSubmissionId`; guarda el envío y luego lo vincula con un `PUT` que solo lleva `formSubmissionId`) y Cancelar (oculto cuando `allowSelfCancel` del evento es `false`).
- **Configuración de B1Admin**: `B1Admin/src/registrations/components/RegistrationSettingsEdit.tsx` contiene los interruptores a nivel de evento (Enable Waitlist, `allowSelfCancel`, `allowPayLater`) y el Mensaje de confirmación, además de los acordeones de Tipos de asistente (con Depósito y edad mínima/máxima), Selecciones y Códigos de descuento (`RegistrationTypesEdit.tsx` / `RegistrationSelectionsEdit.tsx` / `RegistrationCouponsEdit.tsx`), todos con CRUD contra las rutas `/types`, `/selections`, `/coupons`. `CopyRegistrationSetupDialog.tsx` copia la capacidad, la bandera de lista de espera, las etiquetas y el formulario de otro evento con inscripción habilitada a este evento, y envía sus tipos, selecciones y cupones como filas nuevas, omitiendo los que ya existen aquí por nombre (o código); se ejecuta por completo en el cliente sobre las rutas existentes.
- **Lista de B1Admin**: `B1Admin/src/registrations/RegistrationDetailsPage.tsx`: columna Tipo por asistente, columna Pagado/Total con chip de saldo, chips de conteo por tipo, chips de filtro del lado del cliente (estado, tipo, saldo pendiente, sin responder), acciones de fila Cancelar / Restaurar / Eliminar / Promover, **Enviar recordatorio de saldo**, y exportación CSV de las filas filtradas con tipos de asistente, selecciones, pagado/total/saldo y respuestas a las preguntas. `RegistrationDetailDialog.tsx` muestra el libro desde `GET /:id`, edita miembros y cantidades de selección mediante `PUT /:id`, y abre `RegistrationPaymentDialog.tsx` para **Registrar pago**, **Registrar reembolso** y **Reembolsar** por cada cargo (pasarela), controlados en el cliente por `Registrations Edit` para coincidir con el servidor. `RegistrationsPage.tsx` separa la lista de eventos en Próximos y Pasados en el cliente (un evento recurrente sigue en Próximos mientras su RRULE tenga una fecha posterior).

Las búsquedas entre módulos (resolver o crear a la persona invitada, cargar la iglesia para los correos) pasan por `getMembershipModuleGateway()`: el módulo de contenido nunca lee las tablas de membresía directamente.

## Páginas relacionadas

- [Donaciones](./giving.md): la abstracción de pasarela, el registro de proveedores y el modelo de tokenización que reutiliza esta función
- [Endpoints de Content](../api/endpoints/content.md): la superficie REST del módulo de contenido
- [Webhooks](../api/webhooks.md): los eventos `registration.created` y `registration.cancelled`
- [Estructura de módulos](../api/module-structure.md): cómo se organiza del lado del servidor el módulo de contenido
