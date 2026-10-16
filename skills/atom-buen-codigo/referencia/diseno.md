# Diseño: capas, módulos y principios

## Capas

Una app web del stack de Atom tiene estas capas, y cada una conoce solo a la de abajo:

1. **Pantalla** (`app/`, componentes): muestra y junta datos. No calcula precios ni decide permisos.
2. **Lógica del negocio** (`src/<funcionalidad>/logica.ts`): precios, reglas, validaciones de negocio, permisos.
3. **Datos** (`src/<funcionalidad>/datos.ts`): la única capa que habla con Supabase. Marcala con `import "server-only"` si corre en el servidor.
4. **Servicios de afuera** (`src/pagos/`, `src/mails/`, `src/ia/`): un módulo por servicio, con funciones del proyecto. El resto de la app nunca importa el SDK del proveedor.

```tsx
// Mal: la regla de precios vive en el componente
export function Carrito({ items }: { items: Item[] }) {
  const total = items.reduce((s, i) => s + i.precio, 0) * 1.21;
  return <p>Total: ${total}</p>;
}

// Bien: la regla vive en un solo lugar y el componente solo muestra
// src/carrito/logica.ts
export function totalDelCarrito(items: Item[]): Centavos { /* ... */ }
// components/Carrito.tsx
export function Carrito({ items }: { items: Item[] }) {
  return <p>Total: {formatearPesos(totalDelCarrito(items))}</p>;
}
```

## Carpetas por funcionalidad

```
app/turnos/              # rutas
src/turnos/
  componentes/
  logica.ts              # reglas de turnos
  datos.ts               # consultas a la base de turnos
  tipos.ts
src/facturacion/
src/pagos/               # único lugar que conoce a Mercado Pago
```

Lo que cambia junto va junto. Si un cambio chico te obliga a tocar archivos de varias funcionalidades, algo está mal repartido: avisale al usuario.

## Principios que aplican

- **Responsabilidad única (S de SOLID):** cada archivo tiene una sola razón para cambiar. Si un módulo cambia cuando cambian los impuestos y también cuando cambia el diseño del PDF, separalo.
- **Abierto/cerrado (O):** sumar un caso nuevo no debería obligar a tocar código que ya anda. En vez de cadenas de `else if` repetidas en varias funciones, usá un mapa de configuración:

```ts
const MEDIOS = {
  tarjeta:       { comision: 0.06, etiqueta: "Tarjeta" },
  transferencia: { comision: 0,    etiqueta: "Transferencia" },
} as const satisfies Record<string, { comision: number; etiqueta: string }>;
type Medio = keyof typeof MEDIOS;
```

- **Sustitución (L):** si definís un contrato (por ejemplo, "un proveedor de mails tiene `enviar`"), toda implementación lo cumple igual, también en su comportamiento.
- **Interfaces chicas (I):** los componentes y funciones piden solo lo que usan. `Saludo({ nombre })`, no `Saludo({ cliente })`.
- **Inversión de dependencias (D):** la app depende de funciones propias (`crearCobro`), y solo el módulo de pagos depende del proveedor.

```ts
// Mal: en diez archivos
import { MercadoPagoConfig, Preference } from "mercadopago";

// Bien: src/pagos/index.ts es el único que lo importa
export async function crearCobro(pedido: Pedido): Promise<{ urlDePago: string }> { /* ... */ }
```

- **DRY:** cada conocimiento (una regla, un cálculo) tiene una sola representación. Ojo: dos códigos parecidos no siempre son la misma regla; unificá cuando sea el mismo conocimiento, o a la tercera repetición.
- **Componer en vez de heredar:** en React, armá piezas que reciben a otras como hijos o props.
- **KISS y YAGNI:** lo más simple que resuelva lo pedido, sin opciones ni capas por si acaso.

## Estado en la pantalla

No guardes en estado lo que se puede calcular:

```tsx
const [items, setItems] = useState<Item[]>([]);
const cantidad = items.length; // no un useState aparte
```

## Server y client en Next.js

- Por defecto, componentes de servidor. `"use client"` solo donde hace falta interacción.
- Los datos que viajan a un componente cliente se arman en el servidor con solo los campos que muestra.
- Las variables de entorno se leen solo en la capa de datos o en los módulos de servicios.
