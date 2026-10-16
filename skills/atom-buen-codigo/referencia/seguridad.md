# Seguridad

## Nunca confiar en el navegador

Todo lo que viene del cliente se puede cambiar: formularios, parámetros, headers, el estado de la pantalla. Ocultar un botón no es seguridad.

En Next.js, las Server Actions se pueden llamar directamente con un POST, aunque la página que las usa esté protegida. Cada Server Action y cada `route.ts` verifica por su cuenta:

1. **Autenticación:** ¿hay un usuario logueado?
2. **Autorización:** ¿este usuario puede hacer esto sobre este recurso? (que sea suyo, o que su rol lo permita)

```ts
"use server";
export async function borrarFactura(id: string) {
  const usuario = await usuarioActual();
  if (!usuario) throw new NoAutorizado();

  const factura = await obtenerFactura(id);
  if (factura.clienteId !== usuario.clienteId && usuario.rol !== "admin") throw new SinPermiso();

  await eliminarFactura(id);
}
```

Saltear el segundo chequeo permite ver o cambiar datos ajenos cambiando un id en la URL (IDOR, parte del control de acceso roto, A01 del OWASP Top 10:2025).

## RLS en Supabase

- Toda tabla en un esquema expuesto tiene Row Level Security prendido. Una tabla con RLS y sin políticas no entrega nada por la API: es el punto de partida seguro.
- Políticas explícitas por operación (`select`, `insert`, `update`, `delete`) y por rol.

```sql
alter table facturas enable row level security;

create policy "cada cliente ve sus facturas"
  on facturas for select
  to authenticated
  using (cliente_id = auth.uid());
```

- La clave `service_role` (o la clave secreta) saltea RLS: solo en el servidor, nunca en el navegador, nunca en una variable `NEXT_PUBLIC_`.
- RLS es una segunda barrera, no reemplaza el chequeo en el código.

## Claves y variables de entorno

- Nunca escribas una clave en el código. Van en `.env` (que está en `.gitignore`) y en las variables de entorno de Vercel.
- El repositorio tiene un `.env.example` con los nombres y sin valores.
- Cualquier variable `NEXT_PUBLIC_` la ve todo el mundo.
- Si encontrás una clave en el código o en el historial, avisale al usuario: hay que rotarla (generar una nueva y dar de baja la vieja); borrarla del código no alcanza.
- No edites el `.env` del usuario sin preguntar.

## Inyección

Nunca armes SQL, comandos de shell ni expresiones que se ejecuten concatenando texto del usuario. Usá el constructor de consultas de Supabase o consultas parametrizadas.

```ts
// Mal
await db.rpc("buscar", { consulta: `select * from clientes where nombre like '%${texto}%'` });
// Bien
await db.from("clientes").select("id, nombre").ilike("nombre", `%${texto}%`);
```

## XSS

React escapa el texto por defecto. No uses `dangerouslySetInnerHTML` con contenido de usuarios; si hace falta mostrar HTML ajeno, limpialo antes con DOMPurify. Tampoco armes URLs de `href` con texto del usuario sin validar que empiecen con `https://`.

## Devolver lo justo

- Server Actions y rutas devuelven solo lo que la pantalla necesita, no filas enteras de la base.
- A los componentes cliente les llegan solo los campos que muestran.

## Dependencias

- No instales paquetes sin preguntar. Verificá el nombre exacto (hay paquetes falsos con nombres parecidos) y que sea conocido y mantenido.
- `package-lock.json` va al repositorio.

## Datos personales

Pedí y guardá solo los datos que hacen falta. No los mandes a servicios de terceros (incluidas APIs de IA) sin que el usuario lo haya decidido.
