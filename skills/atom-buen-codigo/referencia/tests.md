# Tests

## Para qué

Sin una prueba que puedas correr, "parece terminado" es la única señal que tenés, y los errores los encuentra el usuario. Con una prueba trabajás en ciclo: escribís, corrés, leés qué falló, corregís, hasta que pasa.

## Qué testear siempre

- Cálculos de plata (totales, impuestos, descuentos, cuotas, redondeos).
- Permisos: que cada rol pueda lo que debe y no pueda lo que no.
- Reglas del negocio (vencimientos, cupos, estados permitidos).
- Webhooks: firma inválida, aviso repetido, aviso fuera de orden.
- Cada error que se arregla: primero un test que lo reproduzca y falle, después el arreglo.

No busques el cien por ciento de cobertura. No testees detalles de implementación ni librerías de terceros.

## Tamaños

- **Unitarios** (la mayoría): una función sola, sin base ni red. Rápidos.
- **Integración** (algunos): varias partes juntas, por ejemplo la capa de datos contra una base de prueba.
- **Punta a punta** (pocos): Playwright en un navegador, solo para los recorridos que no pueden fallar (registrarse, comprar, el flujo principal).

## Cuando el pedido trae casos

Si el usuario te da casos de prueba o un comportamiento esperado, escribí primero los tests, corrélos para ver que fallan, y recién después el código hasta que pasen. No modifiques un test para que pase: si un test parece mal, decilo y preguntá.

```ts
import { describe, it, expect } from "vitest";
import { validarCuit } from "./cuit";

describe("validarCuit", () => {
  it("acepta un CUIT con dígito verificador correcto", () => {
    expect(validarCuit("20-12345678-6")).toBe(true);
  });
  it("rechaza un dígito verificador incorrecto", () => {
    expect(validarCuit("20-12345678-0")).toBe(false);
  });
  it("rechaza texto que no es un CUIT", () => {
    expect(validarCuit("abc")).toBe(false);
  });
});
```

## Buenas prácticas

- Un test prueba un comportamiento, con un nombre que lo describe en castellano.
- Preparar, actuar, verificar: datos de entrada, la llamada, lo esperado.
- Nada de depender del orden entre tests ni de la fecha actual sin fijarla.
- Mockeá solo los bordes (servicios de afuera, tiempo), no la lógica propia.
- Usá el framework que ya tenga el proyecto. Si no tiene ninguno, proponé Vitest para unitarios y Playwright para punta a punta, y preguntá antes de instalar.

## Antes de terminar

Corré, en este orden: tests, `npx tsc --noEmit`, `npm run lint`. Mostrale al usuario el resultado. Si algo no se pudo correr, decilo.
