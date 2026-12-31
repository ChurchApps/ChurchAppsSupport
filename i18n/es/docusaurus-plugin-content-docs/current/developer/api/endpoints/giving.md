---
title: "Endpoints de Giving"
description: "Referencia de los endpoints de la API de Giving de ChurchApps: donativos, lotes, fondos, campañas y compromisos, pasarelas, suscripciones y métodos de pago, con reglas de autenticación y permisos."
---

# Endpoints de Giving

<div class="article-intro">

El módulo Giving administra las donaciones, los fondos, las campañas de compromisos, el procesamiento de pagos, las suscripciones y las operaciones financieras relacionadas. Admite varias pasarelas de pago (Stripe, PayPal), gestiona donativos únicos y recurrentes, lleva el control de los lotes de donaciones, registra compromisos contra campañas y procesa webhooks para los eventos de pago asíncronos.

</div>

**Ruta base:** `/giving`

## Donaciones

Ruta base: `/giving/donations`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Enumera todas las donaciones. Filtre con `?batchId=` o `?personId=`. Donations.Enter sin Donations.View puede usar `?batchId=` solo para un lote abierto (`401` para uno cerrado o cualquier otro filtro). Con `?personId=`, se excluyen los donativos a fondos no deducibles (como en los estados de cuenta de donaciones), salvo que quien llama con Donations.View agregue `&includeNonDeductible=1`, lo que hace el registro de persona de B1Admin. Con `?startDate=&endDate=` (solo Donations.View), devuelve las donaciones con fecha dentro del rango (inclusive); ambas fechas son obligatorias en formato `YYYY-MM-DD`, de lo contrario, `400`. Las páginas de estados de cuenta de donaciones de B1Admin piden de esta forma un año calendario, en lugar de todo el historial de la iglesia |
| GET | `/:id` | JWT | Donations.View or Donations.Enter | Obtiene una donación por ID. Donations.Enter sin Donations.View recibe `401` salvo que el lote de la donación esté abierto |
| GET | `/my` | JWT | — | Obtiene las donaciones del usuario actual |
| GET | `/my/summary?year=` | JWT | — | Total de donaciones del usuario actual para un año (por defecto, este año): `{ year, total, count, currency, isConverted }`, con los totales convertidos a la moneda de la iglesia. Alimenta la vista previa de donaciones en el inicio del miembro |
| GET | `/summary` | JWT | Donations.ViewSummary | Obtiene el resumen de donaciones. Filtre con `?startDate=&endDate=&type=`. Use `type=person` para el desglose por persona |
| GET | `/kpis?startDate=&endDate=&fundId=` | JWT | Donations.ViewSummary | Totales del panel para el rango de fechas (desde 2000 hasta hoy cuando se omite), opcionalmente para un solo fondo: `{ totalGiving, avgGift, donorCount, donationCount, currency, isConverted, amountsByCurrency }`. Solo cuenta las donaciones cuyo estado es `complete` o no tiene valor. Los montos se convierten a la moneda de la iglesia con los tipos de cambio del servidor |
| GET | `/exchange-rates` | JWT | — | La moneda de la iglesia y la tabla de tipos de cambio del servidor para ella: `{ base, rates, asOf }`. `base` es la moneda de la primera pasarela; si no hay, la configuración `currency` de la iglesia; si tampoco, `usd`. `rates` está vacío cuando no hay tipos de cambio disponibles. Los tipos de cambio nunca los envía el cliente |
| GET | `/failed` | JWT | Donations.View | Enumera las donaciones con estado `failed`, de la más reciente a la más antigua. Cada fila agrega `gatewayMessage` (el último mensaje de error registrado para el cliente de pasarela de ese donante) y `canRetry` (verdadero cuando alguna de las pasarelas de la iglesia admite reintentos). Reintente una con `POST /giving/donate/retry/:donationId` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Crea o actualiza donaciones (por lote). Solo con Donations.Enter, tanto el lote de destino como (en una actualización) el lote actual de la donación deben estar abiertos, y las ofrendas de la pasarela (las que tienen `transactionId`) no pueden modificarse; de lo contrario, `403 { "error": "This batch is closed." }` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Elimina una donación. Solo Donations.Enter: la donación debe estar en un lote abierto y no ser una ofrenda de la pasarela; de lo contrario, `403` |

### Ejemplo: listar donaciones por lote

```
GET /giving/donations?batchId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "don-456",
    "batchId": "abc-123",
    "personId": "per-789",
    "donationDate": "2025-03-15T00:00:00.000Z",
    "amount": 100.00,
    "method": "card"
  }
]
```

### Ejemplo: obtener el resumen de donaciones

```
GET /giving/donations/summary?startDate=2025-01-01&endDate=2025-12-31
Authorization: Bearer <token>
```

```json
[
  {
    "week": "2025-01-06",
    "fund": "General Fund",
    "totalAmount": 2500.00,
    "count": 15
  }
]
```

## Lotes de donaciones {#donation-batches}

Ruta base: `/giving/donationbatches`

Eliminar un lote también elimina todas las donaciones que contiene.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/?startDate=` | JWT | Donations.ViewSummary or Donations.Enter | Enumera todos los lotes de donaciones, o con `startDate` (`YYYY-MM-DD`; de lo contrario, `400`) solo los fechados en esa fecha o posteriores. Donations.Enter sin Donations.ViewSummary, Donations.View o Donations.Edit obtiene solo los lotes abiertos |
| GET | `/:id` | JWT | Donations.ViewSummary or Donations.Enter | Obtiene un lote de donaciones por ID. Misma regla: un lote cerrado da `404` para Donations.Enter solo |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Crea o actualiza lotes de donaciones. Solo Donations.Enter: actualizar un lote existente requiere que esté abierto; de lo contrario, `403 { "error": "This batch is closed." }`. `status` se ignora aquí, así que guardar un lote no puede reabrirlo |
| POST | `/:id/close` | JWT | Donations.Edit | Cierra un lote: establece `status` en `closed`, `closedDate` en la fecha actual y `closedBy` en el ID de usuario de quien llama. Devuelve el lote |
| POST | `/:id/reopen` | JWT | Donations.Edit | Reabre un lote: establece `status` en `open` y limpia `closedDate` y `closedBy`. Devuelve el lote |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina un lote y todas sus donaciones |

Cada lote incluye `status` (`open` o `closed`; los lotes nuevos y los ya existentes son `open`), `closedDate` y `closedBy`. Donations.Edit puede modificar las donaciones de cualquier lote; Donations.Enter (que aparece como **Enter Donations** en el editor de roles) solo puede leer, agregar, cambiar o eliminar donaciones y divisiones por fondo mientras su lote esté abierto, y por sí solo no ve los lotes cerrados.

## Donar

Ruta base: `/giving/donate`

Gestiona el flujo de donación de cara al público, incluidos los cargos, las suscripciones, los webhooks y el cálculo de comisiones, además de las acciones del personal sobre una ofrenda ya realizada: reintentar un pago fallido y reembolsar uno completado. [Arquitectura de Giving](../../architecture/giving.md) describe el flujo de principio a fin.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/gateways/:churchId` | Public | — | Obtiene las pasarelas de pago disponibles para una iglesia (solo claves públicas) |
| POST | `/client-token` | JWT | — | Genera un token de cliente para inicializar la pasarela |
| POST | `/create-order` | JWT | — | Crea una orden de pago (checkout estilo PayPal) |
| POST | `/charge` | JWT | — | Procesa un cargo de donación única |
| POST | `/subscribe` | JWT | — | Crea una suscripción de donación recurrente |
| POST | `/log` | Public | — | Registra una donación. Cuerpo: `{ donation, fundData }` |
| POST | `/webhook/:provider` | Public | — | Recibe eventos de webhook de pago (Stripe, PayPal). Requiere `?churchId=` |
| POST | `/retry/:donationId` | JWT | Donations.Edit | Reintenta un pago fallido en la pasarela. La donación debe tener estado `failed` y un `transactionId`, y la iglesia necesita una pasarela que admita reintentos (Stripe, y solo para facturas de suscripción fallidas, cuyos IDs de transacción empiezan con `in_`). Pide a la pasarela que vuelva a cobrar la factura, lo que cobra al donante; una vez pagada, el estado de la donación pasa a `complete` y la respuesta es `{ success: true }`. `404` cuando no se encuentra la donación; `400` con `{ error }` para cualquier otro rechazo o un reintento que no tiene éxito |
| POST | `/refund/:donationId` | JWT | Donations.Edit | Reembolsa lo que quede de una donación hecha por pasarela. Un reembolso parcial se realiza en la propia pasarela y llega al donativo mediante el webhook (ver [Reembolsos](../../architecture/giving.md#refunds)). La donación debe tener estado `complete` (o ninguno) y un `transactionId`, y la iglesia necesita una pasarela que admita reembolsos (Stripe, para IDs de transacción que empiezan con `ch_` o `pi_`). Crea el reembolso en la pasarela, que devuelve el dinero al donante, y luego cambia el estado de la donación a `refunded` y devuelve `{ success: true, refundId }`. `404` cuando no se encuentra la donación; `400` con `{ error }` para cualquier otro rechazo o un reembolso que falla |
| POST | `/replay-stripe-events` | JWT | Donations.Edit | Vuelve a procesar eventos de Stripe en un rango de fechas. Cuerpo: `{ startDate, endDate, dryRun }`. Las fechas anteriores al historial de 30 días de eventos de Stripe se completan con sus cargos, desde el 1 de febrero de 2026; los pagos reembolsados y disputados se devuelven como `skipped` |
| POST | `/fee` | Public | — | Calcula las comisiones de la transacción. Cuerpo: `{ type, provider, gatewayId, amount, currency }`. Requiere `?churchId=`. Con `provider` o `gatewayId`, `type: "ach"` devuelve la comisión de banco (ACH), y cualquier otro `type` o uno ausente devuelve la comisión de tarjeta; sin ninguno de los dos, `type` debe ser `creditCard` o `ach` |
| POST | `/captcha-verify` | Public | — | Verifica un token de reCAPTCHA. Cuerpo: `{ token, churchId? }`. Una respuesta humana devuelve `{ response: "human", pass }`, donde `pass` es un pase firmado de donación para invitados válido por 10 minutos (y solo para `churchId` cuando se envía uno) |
| POST | `/register-domain` | Public | — | Registra un dominio del sitio web en la pasarela Stripe de la iglesia como dominio de método de pago, lo que los pagos con monedero digital, como Apple Pay, necesitan en ese host. Cuerpo: `{ churchId, domain }`. El dominio debe ser el subdominio `b1.church` de la iglesia o un dominio personalizado que le pertenezca; de lo contrario, `400`. Devuelve `{ registered: true, created }`, o `{ registered: false, reason }` con `reason` `local` (localhost) o `unsupported`. Una llamada repetida para la misma iglesia y dominio dentro de una hora devuelve `{ registered: true, created: false }` sin contactar a la pasarela. `404` cuando la iglesia no tiene pasarela Stripe; `502` cuando falla la llamada a la pasarela |

Quien llama que no ha iniciado sesión, o cuyo inicio de sesión todavía no pertenece a una iglesia, es un **invitado** en las rutas de dinero.

Cuando la API se ejecuta con `CAPTCHA_ENFORCE=true`, las llamadas de invitados a `/giving/donate/create-order`, `/charge`, `/subscribe`, `/giving/paymentmethods/addcard` y `/giving/paymentmethods/ach-setup-intent-anon` (y a las llamadas `POST /content/registrations/register` de invitados con precio) deben incluir ese `captchaPass` en el cuerpo; de lo contrario, devuelven 403 `Captcha verification required`. El pase puede reutilizarse hasta que venza, porque el flujo de invitados de Stripe hace dos llamadas (agregar tarjeta y luego cargar). Las llamadas de miembros de la iglesia con sesión iniciada no se ven afectadas. `CAPTCHA_ENFORCE` tiene como valor predeterminado `false`; los formularios de donación para invitados de `@churchapps/apphelper` envían el pase automáticamente.

Esas rutas de `/giving` también devuelven `429` después de demasiados intentos en una hora. Quienes tienen Donations.Edit están exentos, salvo en `create-order`. `ach-setup-intent-anon` siempre cuenta como un intento de invitado.

| Quien llama | Intentos por hora | Pagos rechazados por hora |
|---|---|---|
| Invitado | 60 por dirección IP, y 600 intentos de invitado para toda la iglesia | 15 por dirección IP |
| Miembro con sesión iniciada | 200 por inicio de sesión | 15 por inicio de sesión |

### Ejemplo: procesar un cargo de donación

```
POST /giving/donate/charge
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 50.00,
  "currency": "usd",
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 50.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "ch_abc123",
  "status": "succeeded",
  "provider": "stripe"
}
```

### Ejemplo: crear una suscripción recurrente

```
POST /giving/donate/subscribe
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 100.00,
  "customerId": "cus_abc123",
  "interval": { "interval_count": 1, "interval": "month" },
  "billing_cycle_anchor": 1710460800,
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 100.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "sub_xyz789",
  "status": "active",
  "provider": "stripe"
}
```

## Fondos

Ruta base: `/giving/funds`

Ver los fondos no requiere permiso, pero `GET /` incluye los fondos ocultos (con `visible` en `false`) solo para quienes llaman con Donations.View o Donations.Edit.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Enumera todos los fondos |
| GET | `/:id` | JWT | — | Obtiene un fondo por ID |
| GET | `/churchId/:churchId` | Public | — | Obtiene todos los fondos de una iglesia específica (público) |
| GET | `/public/:churchId/:fundId/total?startDate=&endDate=` | Public | — | Obtiene el total de donaciones de un fondo: `{ fundId, totalAmount, donationCount }`. Alimenta el elemento `campaignProgress` del creador de sitios web |
| POST | `/` | JWT | Donations.Edit | Crea o actualiza fondos |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina un fondo |

## Donaciones por fondo

Ruta base: `/giving/funddonations`

Registra cómo se distribuye cada donación entre los fondos.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View | Enumera las donaciones por fondo. Filtre con `?batchId=`, `?donationId=`, `?personId=`, `?fundId=` o `?fundName=`. Opcionalmente agregue `?startDate=&endDate=` para filtrar por fecha. Donations.Enter sin Donations.View puede usar `?batchId=` o `?donationId=` solo para un donativo en un lote abierto |
| GET | `/:id` | JWT | Donations.View | Obtiene una donación por fondo por ID |
| GET | `/my` | JWT | — | Obtiene las donaciones por fondo del usuario actual |
| GET | `/totals?fundId=&startDate=&endDate=` | JWT | Donations.View | Total donado a un fondo, en la moneda de la iglesia: `{ totalAmount, currency, isConverted, amountsByCurrency }`. `fundId` es obligatorio (de lo contrario, `400`); el rango de fechas se aplica solo cuando se envían ambas fechas. Solo cuenta las donaciones cuyo estado es `complete` o no tiene valor |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Crea o actualiza donaciones por fondo (por lote). Solo Donations.Enter: la donación padre debe estar en un lote abierto y no ser una ofrenda de la pasarela; de lo contrario, `403` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Elimina una donación por fondo. La misma regla de lote abierto aplica a Donations.Enter |

## Campañas

Ruta base: `/giving/campaigns`

Una campaña es una colecta de compromisos vinculada a un fondo. Campos: `fundId`, `name`, `description`, `goalAmount`, `startDate`, `endDate` (opcional), `showPublic` y `allowSelfPledge`. El progreso compara los compromisos con las donaciones: el monto donado es la suma de las donaciones por fondo al fondo de la campaña, en donaciones con fecha desde `startDate` hasta `endDate` (sin fecha de cierre cuando no hay `endDate`) cuyo estado es `complete` o no tiene valor, agrupadas por persona.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Enumera las campañas de la iglesia, ordenadas por fecha de inicio y luego por nombre |
| GET | `/:id` | JWT | — | Obtiene una campaña por ID |
| GET | `/churchId/:churchId` | Public | — | Progreso de las campañas públicas de una iglesia: las que tienen `showPublic` activado y cuyo `endDate` aún no ha pasado. Devuelve `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]`, sin datos por persona |
| GET | `/progress` | JWT | Donations.ViewSummary | Totales de progreso de todas las campañas: `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` |
| GET | `/progress/people` | JWT | Donations.ViewSummary | Una fila por persona y por campaña, de todas las campañas: `[{ campaignId, campaignName, personId, pledgeId, pledgedAmount, givenAmount, status }]`. `status` es `notStarted`, `inProgress`, `fulfilled`, `beyondPledged` o `nonPledged` (dio sin haber comprometido). Las donaciones sin persona se agrupan bajo `personId: null` |
| GET | `/:id/progress` | JWT | Donations.ViewSummary | Totales de progreso de una campaña, más `rows` con el mismo desglose por persona (sin `campaignName`). `404` cuando no se encuentra la campaña |
| POST | `/` | JWT | Donations.Edit | Crea o actualiza campañas (por lote) |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina una campaña (borrado lógico) y elimina de forma permanente sus compromisos |

## Compromisos

Ruta base: `/giving/pledges`

Un compromiso es el monto que una persona se compromete a dar a una campaña: `{ campaignId, personId, amount }`. Una persona tiene un compromiso por campaña. Las rutas `/my` permiten a un miembro con sesión iniciada gestionar sus propios compromisos.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Enumera los compromisos. Filtre con `?campaignId=` (solo Donations.View) o `?personId=`. Sin Donations.View, quien llama debe enviar su propio `personId` |
| GET | `/:id` | JWT | Donations.View | Obtiene un compromiso por ID |
| GET | `/my` | JWT | — | Los compromisos del usuario actual con su progreso: `[{ pledge, campaign, givenAmount, status }]`. `givenAmount` es lo que ha donado a esa campaña, y `status` usa los mismos valores que el progreso de la campaña |
| POST | `/` | JWT | Donations.Edit | Crea o actualiza compromisos (por lote). Un compromiso nuevo para una persona que ya tiene uno en esa campaña actualiza el existente en lugar de agregar un segundo |
| POST | `/my` | JWT | — | Crea o cambia el compromiso del usuario actual para una campaña. Cuerpo: `{ campaignId, amount }`. `amount` debe ser mayor que cero y la campaña debe tener `allowSelfPledge` activado; de lo contrario, `400`. Si ya existe un compromiso para esa campaña, se actualiza |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina un compromiso |
| DELETE | `/my/:id` | JWT | — | Elimina uno de los compromisos propios del usuario actual. `401` cuando el compromiso no es suyo o no existe |

## Pasarelas

Ruta base: `/giving/gateways`

Administra la configuración de las pasarelas de pago (Stripe, PayPal, etc.). Los secretos de la pasarela se cifran en reposo.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Enumera todas las pasarelas de la iglesia |
| GET | `/:id` | JWT | Settings.Edit | Obtiene una pasarela por ID |
| GET | `/churchId/:churchId` | Public | — | Obtiene las pasarelas de una iglesia (solo claves públicas) |
| GET | `/configured/:churchId` | Public | — | Comprueba si una iglesia tiene una pasarela de pago configurada |
| POST | `/` | JWT | Settings.Edit | Crea o actualiza pasarelas (cifra las claves, aprovisiona webhooks y productos) |
| PATCH | `/:id` | JWT | Settings.Edit | Actualiza parcialmente una pasarela |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina una pasarela (también elimina sus webhooks) |

### Ejemplo: comprobar la configuración de la pasarela

```
GET /giving/gateways/configured/church-123
```

```json
{
  "configured": true
}
```

## Clientes

Ruta base: `/giving/customers`

Vincula a las personas con sus registros de cliente en la pasarela de pago.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Enumera todos los clientes |
| GET | `/:id` | JWT | Donations.ViewSummary or own record | Obtiene un cliente por ID |
| GET | `/:id/subscriptions` | JWT | Donations.ViewSummary or own record | Obtiene las suscripciones de pasarela de un cliente |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina un cliente |

## Suscripciones

Ruta base: `/giving/subscriptions`

Administra las suscripciones de donación recurrente.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Enumera todas las suscripciones |
| GET | `/:id` | JWT | Donations.ViewSummary | Obtiene una suscripción por ID |
| POST | `/` | JWT | Donations.Edit or own subscription | Actualiza suscripciones con la pasarela de pago |
| POST | `/:id/pause` | JWT | Donations.Edit or own subscription | Pausa una donación recurrente en la pasarela de pago. Un `provider` opcional (en la consulta o en el cuerpo) elige la pasarela; si no, se usa el proveedor del cliente de la suscripción y, después, cualquier pasarela que admita suscripciones. En Stripe esto establece `pause_collection` con el comportamiento `void`, de modo que las facturas generadas durante la pausa se anulan y no se cobra al donante. El registro de suscripción guardado no cambia. Devuelve `{ success: true }`. `400` cuando no hay pasarela configurada; `500` `{ error: "Subscription pause failed" }` cuando la pasarela rechaza la llamada, lo que ocurre con todas las pasarelas distintas de Stripe |
| POST | `/:id/resume` | JWT | Donations.Edit or own subscription | Reanuda una donación recurrente pausada (en Stripe, quita `pause_collection` para que los cobros continúen). Misma selección de pasarela, permiso y respuestas que `/pause`, con `500` `{ error: "Subscription resume failed" }` si falla |
| DELETE | `/:id` | JWT | Donations.Edit or own subscription | Cancela una suscripción y la elimina de la base de datos. Cuerpo: `{ provider, reason }` |

## Fondos de suscripción

Ruta base: `/giving/subscriptionfunds`

Registra las asignaciones de fondos de las suscripciones recurrentes.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own subscription | Enumera los fondos de suscripción. Filtre con `?subscriptionId=` |
| GET | `/:id` | JWT | Donations.ViewSummary | Obtiene un fondo de suscripción por ID |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina un fondo de suscripción |
| DELETE | `/subscription/:id` | JWT | Donations.Edit or own subscription | Elimina todos los fondos de una suscripción |

## Métodos de pago

Ruta base: `/giving/paymentmethods`

Administra los métodos de pago guardados (tarjetas, cuentas bancarias) mediante las API de las pasarelas de pago.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/personid/:id` | JWT | Donations.View or own personId | Obtiene todos los métodos de pago guardados de una persona (tarjetas, cuentas bancarias) |
| POST | `/addcard` | JWT | — | Adjunta un método de pago con tarjeta. Cuerpo: `{ id, personId, customerId, email, name, churchId, provider }` |
| POST | `/updatecard` | JWT | Donations.Edit or own personId | Actualiza los datos de la tarjeta. Cuerpo: `{ personId, paymentMethodId, cardData, provider }` |
| POST | `/ach-setup-intent` | JWT | Donations.Edit or own personId | Crea un SetupIntent ACH de Stripe para vincular una cuenta bancaria. Cuerpo: `{ personId, customerId, email, name, churchId }` |
| POST | `/ach-setup-intent-anon` | Public | — | Crea un SetupIntent ACH anónimo para donaciones de invitados. Cuerpo: `{ email, name, churchId, gatewayId }` |
| POST | `/addbankaccount` | JWT | Donations.Edit or own personId | Agrega una cuenta bancaria mediante un token (obsoleto; use `ach-setup-intent`). Cuerpo: `{ id, personId, customerId, email, name }` |
| POST | `/updatebank` | JWT | Donations.Edit or own personId | Actualiza los datos de la cuenta bancaria. Cuerpo: `{ paymentMethodId, personId, bankData, customerId }` |
| POST | `/verifybank` | JWT | Donations.Edit or own customer | Verifica una cuenta bancaria con micro-depósitos. Cuerpo: `{ paymentMethodId, customerId, amountData }` |
| DELETE | `/:id/:customerid` | JWT | Donations.Edit or own customer | Elimina un método de pago (tarjeta o cuenta bancaria). Devuelve `409` con `code: "payment_method_in_use"` cuando una donación recurrente activa todavía lo usa; cancele o reasigne primero la suscripción |

## Registro de eventos

Ruta base: `/giving/eventLog`

Registra los eventos de webhook de la pasarela de pago para auditoría y deduplicación.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Enumera todos los registros de eventos |
| GET | `/:id` | JWT | Donations.ViewSummary | Obtiene un registro de evento por ID |
| GET | `/type/:type` | JWT | Donations.ViewSummary | Obtiene los registros de eventos filtrados por tipo de evento |
| POST | `/` | JWT | Donations.Edit | Crea o actualiza registros de eventos |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina un registro de evento |

## Páginas relacionadas

- [Arquitectura de Giving](../../architecture/giving.md): mapa del sistema de pasarelas, flujo de donación, webhooks y recuperación de pagos fallidos
- [Endpoints de Membership](./membership.md): personas, iglesias, grupos, roles y permisos
- [Autenticación y permisos](./authentication.md): flujo de inicio de sesión, JWT, OAuth y modelo de permisos
- [Estructura de módulos](../module-structure.md): patrones de organización del código
