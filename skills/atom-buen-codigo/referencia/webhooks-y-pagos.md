# Webhooks y pagos

Un webhook es un aviso que otro sistema (Mercado Pago, Stripe, otra app) manda a una URL pública del proyecto. Es la parte más delicada de cualquier sistema que cobra: si falla, se cobra sin registrar o se registra dos veces.

## Las cuatro reglas

1. **Verificar la firma.** La URL es pública: cualquiera puede mandarle un "pago aprobado" falso. Mercado Pago firma en el header `x-signature` (validación HMAC con la clave secreta del webhook); Stripe en `Stripe-Signature` (con el secreto `whsec_...`). Si la firma no coincide, responder 401 y no hacer nada. Stripe exige el cuerpo crudo para verificar: leé `await req.text()` antes de parsear.
2. **Responder rápido.** Mercado Pago espera HTTP 200 o 201 en 22 segundos; si no, reintenta cada 15 minutos. Stripe pide devolver 2xx antes de cualquier lógica pesada. Verificar, guardar, responder; lo pesado (mails, facturas, PDFs) va después.
3. **Procesar una sola vez (idempotencia).** El mismo aviso puede llegar más de una vez. Guardá el id del aviso en una tabla con clave primaria; si ya estaba, respondé 200 sin hacer nada.
4. **Consultar el estado real.** El orden de los avisos no está garantizado. Usá el aviso como señal y consultá a la API del proveedor el estado actual del pago antes de actualizar nada. Mercado Pago recomienda pedir el recurso completo a su API después de recibir la notificación.

## Plantilla

```ts
// app/api/webhooks/pagos/route.ts
export async function POST(req: Request) {
  const cuerpo = await req.text();
  if (!firmaValida(req.headers, cuerpo)) return new Response("firma inválida", { status: 401 });

  const aviso = AvisoDePago.parse(JSON.parse(cuerpo)); // Zod
  // eventos_procesados.id es primary key: un id repetido no entra (código 23505)
  const { error } = await db.from("eventos_procesados").insert({ id: aviso.id, proveedor: "mercadopago" });
  if (error?.code === "23505") return new Response("ya procesado", { status: 200 });
  if (error) throw error;

  await encolarProcesamiento(aviso.id); // lo pesado, aparte
  return new Response("ok", { status: 200 });
}

// procesamiento (aparte):
async function procesarAviso(id: string) {
  const pago = await consultarPagoEnProveedor(id);   // estado real, no lo que dice el aviso
  await actualizarPedidoSegunPago(pago);            // idempotente: setear estado, no sumar
}
```

```sql
create table eventos_procesados (
  id text primary key,
  proveedor text not null,
  recibido_en timestamptz not null default now()
);
alter table eventos_procesados enable row level security; -- solo el servidor escribe
```

## Reglas para cobros

- Montos en centavos, enteros. Al crear un cobro en un proveedor, convertí a la unidad que pide su API y verificá la moneda.
- El precio siempre se calcula en el servidor; nunca se toma del cliente.
- Las operaciones del lado del proveedor que crean algo (un cobro, una devolución) usan clave de idempotencia si el proveedor la soporta (Stripe: header `Idempotency-Key`), para poder reintentar sin duplicar.
- Actualizar estados con "setear" (`estado = 'pagado'`), nunca con "sumar" (`pagado = pagado + monto`), así un reproceso no duplica.
- Todo lo que toca plata tiene tests, incluido el caso de aviso repetido y el de firma inválida.
- Registrá cada aviso recibido y cada cambio de estado de un pago.

## Probar webhooks en local

- Stripe: `stripe listen --forward-to localhost:3000/api/webhooks/pagos`.
- Mercado Pago: usar las credenciales de prueba y una URL pública temporal (por ejemplo, con un túnel) configurada en el panel de notificaciones.
