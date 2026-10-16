# Datos y errores

## Validar lo que entra

Todo lo que no controla el código se valida con Zod antes de usarlo: formularios, `searchParams`, parámetros de ruta, cuerpos de webhooks, respuestas de otras APIs. Los tipos de TypeScript no alcanzan: no existen cuando la app corre.

```ts
import { z } from "zod";

const TurnoNuevo = z.object({
  fecha: z.coerce.date().min(new Date(), "La fecha ya pasó"),
  profesionalId: z.string().uuid(),
});

export async function crearTurno(form: FormData) {
  "use server";
  const datos = TurnoNuevo.safeParse(Object.fromEntries(form));
  if (!datos.success) return { error: datos.error.issues[0].message };
  await guardarTurno(datos.data); // el precio lo calcula el servidor; nunca viene del form
}
```

Los valores que decide el negocio (precios, descuentos, roles) nunca se toman del cliente: se calculan o se leen en el servidor.

## Variables de entorno

Validalas al arrancar, así si falta una la app no levanta y dice cuál:

```ts
const Entorno = z.object({
  NEXT_PUBLIC_SUPABASE_URL: z.string().url(),
  SUPABASE_SERVICE_ROLE_KEY: z.string().min(1),
  MP_ACCESS_TOKEN: z.string().min(1),
});
export const entorno = Entorno.parse(process.env);
```

Nunca `process.env.X || ""`.

## Errores

- Nada de `catch` vacíos ni de `catch` que solo hace `console.log` y sigue como si nada.
- **Esperados** (tarjeta rechazada, mail repetido, turno ocupado): se modelan como resultado o error propio y se muestran al usuario con qué hacer.
- **Inesperados** (la base no responde, se cayó un servicio): se registran con contexto y al usuario se le muestra un mensaje general, sin detalles internos ni stack traces.
- Nunca muestres "¡Listo!" si la operación no terminó bien.

```ts
try {
  await cobrar(pedido);
  return { ok: true, mensaje: "Pago recibido" };
} catch (error) {
  if (error instanceof PagoRechazado) return { ok: false, mensaje: "La tarjeta fue rechazada. Probá con otra." };
  registrarError(error, { pedidoId: pedido.id });
  return { ok: false, mensaje: "No pudimos cobrar. No se hizo ningún cargo; probá de nuevo en unos minutos." };
}
```

## Registros

Registrá errores con contexto (qué se hacía, qué id) y eventos del negocio (cobros, webhooks recibidos, cambios de permisos). Nunca registres contraseñas, tokens, claves, números de tarjeta ni datos personales que no hagan falta.

## Plata

- Siempre en centavos, como entero. Columna `integer` o `bigint`. Tipo `type Centavos = number`.
- Nunca operes plata con decimales: en JavaScript, `10.10 + 20.20` da `30.299999999999997`.
- Al mostrar: `new Intl.NumberFormat("es-AR", { style: "currency", currency: "ARS" }).format(centavos / 100)`.
- Al redondear (porcentajes, cuotas), redondeá una sola vez y al final, y decidí dónde va la diferencia de centavos.

## Fechas

- Columnas `timestamptz` (Postgres las guarda en UTC). Nunca `timestamp` sin zona.
- En el código, fechas completas (`Date` o ISO con zona). Nada de strings tipo `"10/03"` para guardar.
- La zona horaria se aplica solo al mostrar:

```ts
new Intl.DateTimeFormat("es-AR", {
  timeZone: "America/Argentina/Buenos_Aires",
  dateStyle: "full",
  timeStyle: "short",
}).format(turno.inicio);
```

## Transacciones

Si varias escrituras tienen que pasar todas o ninguna, van en una función de Postgres y se llaman con `supabase.rpc(...)`. La librería de Supabase del cliente no agrupa varias operaciones en una transacción.

```sql
create function confirmar_pedido(p_pedido uuid) returns void as $$
begin
  update productos set stock = stock - 1
    where id = (select producto_id from pedidos where id = p_pedido);
  insert into facturas (pedido_id) values (p_pedido);
end;
$$ language plpgsql;
```

## Migraciones

- Todo cambio de estructura va en una migración nueva, en la carpeta de migraciones del proyecto.
- Nunca edites una migración que ya se aplicó: escribí otra que corrija.
- Toda tabla nueva sale con RLS prendido y sus políticas (ver `seguridad.md`).
- Antes de una migración que borra o transforma datos, avisale al usuario qué datos se afectan.

## Consultas

- Pedí solo las columnas que usás: `.select("id, nombre")`, no `.select("*")`.
- Listas que pueden crecer: paginadas (`.range(desde, hasta)`).
- No consultes dentro de un bucle si se puede traer todo en una consulta.
