# Revisión antes de dar algo por terminado

Repasá esta lista antes de decir que terminaste. Si algo no se cumple, arreglalo o avisale al usuario.

## Comprobado

- [ ] Corrí los tests, el chequeo de tipos (`npx tsc --noEmit`) y el linter, y pasan.
- [ ] Le muestro al usuario qué corrí y qué dio, y digo qué no pude comprobar.
- [ ] Si arreglé un error, hay un test que lo reproduce.

## Alcance

- [ ] Hice solo lo que se pidió. Lo que vi para mejorar fuera de la tarea va como sugerencia, no en el cambio.
- [ ] No agregué opciones, parámetros, capas ni archivos que nadie pidió.
- [ ] No instalé librerías sin preguntar.
- [ ] No mezclé refactor con funcionalidad nueva.

## Código

- [ ] Reusé lo que ya existía en vez de duplicarlo.
- [ ] Nombres claros, funciones chicas, sin `any`, sin números mágicos.
- [ ] Sin `console.log` de depuración, código comentado ni datos de prueba olvidados.
- [ ] Cada cosa en su capa: los componentes no llaman a la base ni calculan reglas del negocio.

## Datos y seguridad

- [ ] Lo que entra de afuera está validado con Zod.
- [ ] Cada Server Action o ruta nueva verifica quién llama y si el recurso le pertenece.
- [ ] Las tablas nuevas tienen RLS y políticas.
- [ ] Ninguna clave quedó en el código; las variables nuevas están en `.env.example`.
- [ ] Plata en centavos, fechas en `timestamptz`.
- [ ] Los cambios de base están en una migración nueva; no edité migraciones aplicadas.
- [ ] Los errores no se esconden: mensaje claro al usuario y registro con contexto.

## Entrega

- [ ] Estoy en una rama, no en main.
- [ ] Commits chicos con mensajes que dicen qué cambió.
- [ ] Le dejo al usuario un resumen corto: qué cambió, por qué, y si hay algo que tenga que hacer (variables de entorno nuevas, migraciones para aplicar).
