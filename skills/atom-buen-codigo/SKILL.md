---
name: atom-buen-codigo
description: "Estándares de código de Atom para apps web con Next.js, React, TypeScript, Supabase y Vercel. Usar siempre que vayas a escribir, modificar, refactorizar, revisar o planear código en este proyecto, aunque el pedido no lo mencione, por ejemplo una pantalla nueva, un formulario, una consulta a la base, un webhook, un cobro o el arreglo de un error. Define cómo trabajar (planear, buscar antes de crear, cambios chicos, comprobar con tests), cómo escribir el código (nombres, funciones, capas, nada de más) y lo que no puede fallar (validación, errores, seguridad, plata, fechas y webhooks)."
---

# Estándares de código de Atom

Este proyecto sigue estos estándares. Aplicalos en todo el código que escribas o toques, sin esperar a que te lo pidan. Si una regla choca con algo que el usuario pidió explícitamente, hacé lo que pidió y avisale en una línea qué regla quedó de lado.

Las reglas de abajo son las obligatorias. Para el detalle y los ejemplos de cada tema, leé el archivo de `referencia/` que corresponda a la tarea (tabla al final). No hace falta leerlos todos: solo el del tema que vas a tocar.

## 1. Cómo trabajar

1. **Entendé antes de escribir.** Si la tarea toca más de un archivo o no está clara, primero leé el código relevante y proponé un plan corto (qué archivos cambian y cómo). Esperá a que el usuario lo apruebe antes de escribir. Si el cambio se describe en una oración (un texto, un error obvio de una línea), hacelo directo.
2. **Buscá antes de crear.** Antes de escribir una función, un componente, un tipo o un estilo, buscá en el proyecto si ya existe algo que lo resuelva o algo parecido. Reusalo o extendelo.
3. **Imitá lo que ya está.** Antes de crear un archivo o un patrón nuevo, mirá cómo está hecho algo parecido en el proyecto y hacelo igual: misma estructura, mismos nombres, mismo manejo de errores.
4. **Una cosa por vez.** Hacé solo lo que se pidió. Si ves algo para mejorar fuera de la tarea, anotalo al final como sugerencia; no lo hagas en el mismo cambio. Nunca mezcles un refactor con funcionalidad nueva.
5. **Comprobá lo que hiciste.** No des nada por terminado sin correr las pruebas que tenga el proyecto: tests, chequeo de tipos (`npx tsc --noEmit`) y linter (`npm run lint`). Si algo falla, corregilo y volvé a correr.
6. **Mostrá evidencia.** Al terminar, decí qué corriste y qué dio. Nunca digas "listo" o "ya funciona" sin haberlo comprobado. Si algo no lo pudiste comprobar, decilo.
7. **Preguntá antes de** instalar librerías, cambiar la estructura de la base, borrar archivos, tocar el `.env` o cambiar algo que afecte a todo el proyecto.

## 2. Cómo escribir el código

- **TypeScript en modo estricto.** No uses `any`. Si no sabés el tipo, usá `unknown` y validalo antes de usarlo.
- **Nombres que digan qué son**, en el idioma del negocio: `clientesConDeuda`, `calcularTotalConIva`. Nada de abreviaturas (`calc`, `tmp`, `d`) ni nombres genéricos (`data`, `info`, `manager`). Funciones con verbo; booleanos como pregunta (`estaPagado`). Un mismo concepto se llama igual en todo el proyecto.
- **Cada función hace una sola cosa.** Si valida, guarda y avisa, son tres funciones y una que las llama en orden.
- **Salí temprano.** Resolvé primero los casos que cortan (`if (!usuario) return ...`) y dejá el camino normal sin anidar. Nunca más de dos niveles de `if`.
- **Nada de números mágicos.** Los valores con significado van en constantes con nombre (`IVA`, `HORAS_MINIMAS_PARA_CANCELAR`).
- **Comentarios solo para el porqué** (una regla del negocio, una limitación de otra herramienta, algo que se probó y no anduvo). No comentes lo que el código ya dice.
- **Que el código haga lo que parece.** Una función que lee no modifica nada; si una función guarda, manda o borra, su nombre lo dice.

## 3. Dónde va cada cosa

- **Capas separadas.** Los componentes solo muestran y juntan datos. La lógica del negocio (precios, reglas, permisos) vive en su módulo. Solo la capa de datos habla con la base.
- **Organizá por funcionalidad** (`src/turnos/`, `src/facturacion/`), cada una con sus componentes, su lógica, sus datos y sus tipos. Nada de archivos `utils` o `helpers` que mezclen temas.
- **Cada regla del negocio en un solo lugar.** Si un cálculo o una regla aparece en dos lugares, unificalo.
- **Una sola fuente de verdad.** Cada dato tiene un dueño (casi siempre la base). Lo que se puede calcular a partir de otro dato, se calcula; no se guarda dos veces.
- **Servicios de afuera en su propio módulo.** Pagos, mails, IA o archivos se usan a través de un módulo con funciones propias del proyecto (`crearCobro`, `enviarMail`). El resto de la app nunca importa directamente el SDK del proveedor.
- **Los componentes reciben solo las props que usan**, no objetos enteros.

## 4. Nada de más

- **La solución más simple que resuelva lo pedido.** No agregues opciones, parámetros, capas, abstracciones ni casos "por si acaso". Si creés que algo más hace falta, proponelo; no lo hagas.
- **No instales librerías sin preguntar.** Primero usá lo que ya tiene el proyecto.
- **No optimices sin un problema medido.** Sí: paginá las listas largas y pedí a la base solo las columnas que usás.

## 5. Lo que no puede fallar

- **Validá todo lo que entra de afuera** (formularios, parámetros de URL, webhooks, respuestas de otras APIs) con Zod, antes de usarlo. Lo que no cumple se rechaza con un mensaje claro.
- **No escondas errores.** Nada de `catch` vacíos. Errores esperados (tarjeta rechazada, mail repetido): mensaje claro al usuario con qué hacer. Inesperados: se registran con contexto (qué se hacía, con qué id) y al usuario le llega un mensaje general sin datos internos.
- **Fallá rápido.** Si falta algo necesario (una variable de entorno, un dato obligatorio), cortá enseguida con un mensaje que diga qué falta. Nada de valores por defecto que tapen el problema.
- **La plata en centavos, como entero** (columna `integer` o `bigint`). Solo se convierte al mostrarla.
- **Las fechas como `timestamptz`** (se guardan en UTC). La zona horaria se aplica solo al mostrar, con `Intl.DateTimeFormat`.
- **Lo que va junto se guarda junto.** Operaciones que tienen que hacerse todas o ninguna (descontar stock y facturar) van en una transacción, con una función de la base llamada por `rpc`.
- **Migraciones:** todo cambio de base va en una migración nueva. Nunca edites una migración que ya se aplicó.
- **Registrá lo importante** (errores, cobros, webhooks, cambios de permisos). Nunca registres contraseñas, claves ni datos de tarjetas.

## 6. Seguridad

- **No confíes en lo que llega del navegador.** Cada Server Action y cada ruta de API verifica quién la llama (autenticación) y si el recurso que pide le pertenece o su rol lo permite (autorización), aunque la pantalla ya esté protegida.
- **RLS en todas las tablas**, con políticas explícitas. La clave `service_role` (secreta) solo se usa en el servidor; nunca en el navegador ni en una variable `NEXT_PUBLIC_`.
- **Claves en variables de entorno**, nunca en el código. `NEXT_PUBLIC_` solo para valores que pueden ser públicos. En el repositorio va un `.env.example` sin valores.
- **Nunca armes SQL ni comandos pegando texto del usuario.** Usá el constructor de consultas de Supabase o consultas parametrizadas.
- **No uses `dangerouslySetInnerHTML`** con contenido de usuarios. Si hace falta mostrar HTML ajeno, limpialo con DOMPurify.
- **Devolvé solo lo necesario.** Pedí a la base las columnas que usás y mandá a los componentes del cliente solo lo que muestran.

## 7. Webhooks y pagos

Todo webhook: (1) verifica la firma del proveedor (`x-signature` en Mercado Pago, `Stripe-Signature` en Stripe) y rechaza si no coincide; (2) guarda el id del aviso en una tabla con clave única y, si ya estaba, responde 200 sin hacer nada; (3) responde 200 enseguida y deja lo pesado (mails, facturas) para después; (4) consulta a la API del proveedor el estado actual del pago antes de actualizar nada, sin depender del orden de los avisos.

## 8. Tests, ramas y entrega

- **Lo crítico tiene tests:** cobros, cálculos de plata, permisos y reglas del negocio. Cada error que arreglás viene con un test que lo reproduce.
- **Cuando el pedido trae casos de prueba**, escribí primero los tests, comprobá que fallan, y después el código hasta que pasen.
- **Trabajá en una rama, nunca directo en main.** Commits chicos, cada uno cuando algo anda, con un mensaje que diga qué cambió.
- **Antes de terminar**, repasá la lista de `referencia/revision.md`.

## Referencia por tema

| Si vas a… | Leé |
|---|---|
| Diseñar o reorganizar módulos, carpetas o componentes | `referencia/diseno.md` |
| Validar datos, manejar errores, plata, fechas, transacciones o migraciones | `referencia/datos-y-errores.md` |
| Tocar autenticación, permisos, RLS, claves o datos sensibles | `referencia/seguridad.md` |
| Hacer o cambiar un webhook o cualquier cosa con pagos | `referencia/webhooks-y-pagos.md` |
| Escribir o arreglar tests | `referencia/tests.md` |
| Dar algo por terminado | `referencia/revision.md` |
