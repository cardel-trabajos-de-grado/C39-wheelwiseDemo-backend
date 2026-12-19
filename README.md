# Wheel Wise: demostración del backend

Servidor Express mínimo que devuelve los datos de una motocicleta de ejemplo. Es el repositorio más antiguo del trabajo, con un solo commit del 7 de noviembre de 2023.

| | |
|---|---|
| Trabajo de grado | Prototipo web de un sistema de recomendación de compras de motocicletas |
| Autor | Robinson López Sanclemente |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2024 |
| Repositorios del trabajo | [C39-wheel-wise--](https://github.com/cardel-trabajos-de-grado/C39-wheel-wise--): prototipo final y versión más completa, con cliente y servidor<br>[C39-wheel-whise-db-util-master](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-db-util-master): extracción y carga del catálogo de motocicletas<br>[C39-wheelwiseDemo-backend](https://github.com/cardel-trabajos-de-grado/C39-wheelwiseDemo-backend): demostración inicial del backend (este repositorio)<br>[C39-wheelwise](https://github.com/cardel-trabajos-de-grado/C39-wheelwise): primer frontend<br>[C39-wheel-whise](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise): variante del primer frontend, con redirección tras el ingreso<br>[C39-wheel-whise-back](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-back): plantilla de backend sin desarrollar<br>[C39-wheel-whise-](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-): interfaz alterna en Remix |
| Repositorio original | https://github.com/RobinsonJr017/wheelwiseDemo-backend |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C39-wheelwise-web/ |

## De qué trata

El trabajo de grado construyó un prototipo web que recomienda motocicletas según las necesidades del comprador. La versión más completa es [C39-wheel-wise--](https://github.com/cardel-trabajos-de-grado/C39-wheel-wise--), donde se describe el trabajo entero.

## Cómo funciona

`GET /demo`, en el puerto 3000, responde siempre el mismo objeto JSON: una motocicleta Victory Shock modelo 2023, con precio, ficha técnica, colores, marca, frenos y fotos. Sus campos coinciden en gran parte con la tabla `Moto` que más adelante definió [C39-wheel-whise-db-util-master](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-db-util-master). No hay base de datos ni recomendación.

## Tecnologías

TypeScript y Express 4, sobre una plantilla de proyecto para Node.js con módulos ESM.

## Estructura del repositorio

```text
src/index.ts             servidor y datos de ejemplo
package.json             dependencias y comandos
tsconfig.json            configuración de TypeScript
```

## Cómo ejecutarlo

Los pasos salen del código y de los manifiestos; no se volvieron a probar. Hace falta Node.js con pnpm.

```bash
pnpm install
pnpm run build
node build/index.js
```

La respuesta queda en <http://localhost:3000/demo>.

## Licencia

MIT, según `LICENSE` y `package.json`. El archivo conserva el marcador `<AuthorName>` de la plantilla en lugar del titular.
