# atom-buen-codigo

Los estándares de código de Atom, listos para que los use tu Claude. Una vez instalada, Claude Code usa esta skill solo cada vez que escribe o cambia código en tu proyecto: no tenés que nombrarla ni acordarte de pedírsela.

## Qué hace

Le enseña a Claude cómo trabajamos en Atom:

- **Cómo trabajar:** planear antes de escribir, buscar si algo ya existe antes de crearlo, hacer una cosa por vez y comprobar con tests antes de decir que terminó.
- **Cómo escribir el código:** nombres claros, funciones chicas, cada cosa en su capa, nada de más.
- **Lo que no puede fallar:** validar lo que entra, no esconder errores, seguridad, plata en centavos, fechas con zona horaria y webhooks de pago bien hechos.

Está pensada para apps con Next.js, React, TypeScript, Supabase y Vercel.

## Cómo instalarla

### Opción 1: con un comando

En la carpeta de tu proyecto, en la terminal:

```bash
npx skills add AtomLabsAI/skill-buen-codigo
```

Por defecto queda en el proyecto (`.claude/skills/`), así la tiene todo el que trabaje ahí. Para tenerla en todos tus proyectos, agregá `-g`.

### Opción 2: que la instale Claude

Abrí tu proyecto en Claude Code y escribile:

> Instalá en este proyecto la skill de https://github.com/AtomLabsAI/skill-buen-codigo (la carpeta skills/atom-buen-codigo va en .claude/skills).

### Opción 3: a mano

Descargá este repositorio (botón **Code → Download ZIP**) y copiá la carpeta `skills/atom-buen-codigo` en uno de estos lugares:

- **Solo para este proyecto:** `.claude/skills/atom-buen-codigo/` dentro del proyecto.
- **Para todos tus proyectos:** `C:\Users\<tu usuario>\.claude\skills\atom-buen-codigo\` en Windows, o `~/.claude/skills/atom-buen-codigo/` en Mac.

## Cómo comprobar que quedó

Abrí una sesión nueva y escribí `/`: tiene que aparecer `atom-buen-codigo`. Otra forma es pedirle algo de código y preguntarle si usó alguna skill.

## Qué hay adentro

```
skills/atom-buen-codigo/
  SKILL.md                    las reglas obligatorias (Claude las lee cuando va a codear)
  referencia/
    diseno.md                 capas, carpetas y principios (SOLID, DRY, KISS, YAGNI)
    datos-y-errores.md        validación, errores, plata, fechas, transacciones, migraciones
    seguridad.md              permisos, RLS, claves, inyección, XSS
    webhooks-y-pagos.md       firma, idempotencia, Mercado Pago y Stripe
    tests.md                  qué testear y cómo
    revision.md               lo que Claude repasa antes de decir que terminó
```

Claude lee el `SKILL.md` cuando va a escribir código, y cada archivo de `referencia/` solo cuando la tarea toca ese tema.

## El manual, para leerlo vos

La skill es para Claude. Si querés entender las reglas, en `manual.html` está el **Manual de buen código**: 71 fichas en 16 partes, cada una con un ejemplo mal y bien, buscador, filtro por nivel, listas de control y un glosario.

Para abrirlo, entrá a [`manual.html`](manual.html), tocá el botón de descargar (**Download raw file**, arriba a la derecha) y abrí el archivo con tu navegador. No hace falta instalar nada.

## Adaptarla a tu proyecto

Si tu proyecto usa otra tecnología, abrí el `SKILL.md` y cambiá lo que no aplique, o pedíselo a Claude: "adaptá la skill atom-buen-codigo a este proyecto". Si tu app no cobra, la parte de webhooks y pagos no molesta: Claude solo la lee cuando hace falta.

## Actualizaciones

Si la instalaste con `npx skills add`, traé la última versión con:

```bash
npx skills update
```
