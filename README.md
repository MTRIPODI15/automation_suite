# SauceDemo – Automatización de pruebas E2E

Suite de pruebas end-to-end para [SauceDemo](https://www.saucedemo.com), una tienda online de demostración creada para practicar testing.

Los escenarios están escritos en Gherkin y se ejecutan con pytest-bdd y Playwright. La suite corre en GitHub Actions en cada push, en Chromium y Firefox.

## Herramientas

- Python 3.12
- Playwright con pytest-playwright
- pytest-bdd (escenarios en Gherkin)
- pytest-html (reporte HTML)
- GitHub Actions (CI)

## Estructura del proyecto

| Directorio | Descripción |
|:--:|:--:|
| features/ | Escenarios en Gherkin, un archivo por funcionalidad |
| pages/ | Page Object Model: una clase por página |
| tests/ | Step definitions |
| tests/conftest.py | Fixtures de page objects y steps compartidos por varias funcionalidades |
| conftest.py | Hook que marca los defectos conocidos como fallas esperadas |
| pytest.ini | URL base, rutas de tests y opciones de evidencia |
| .github/ | Pipeline de CI |

Los page objects concentran los locators y las acciones de cada página en un solo lugar. Los step definitions solo llaman a los page objects, por lo que si la página cambia, la corrección se hace en un único archivo.

## Alcance de las pruebas

- Login: usuario válido, usuario bloqueado, contraseña incorrecta, usuario vacío y contraseña vacía
- Ordenamiento de productos: por nombre y por precio, en ambos sentidos
- Carrito: agregar productos, quitar productos, verificar el contenido del carrito
- Checkout: completar la compra desde el login hasta la confirmación, y campos obligatorios
- Defectos conocidos: tres escenarios con problem_user (ver más abajo)

En total hay 19 tests: 16 para el comportamiento esperado y 3 para defectos conocidos.

## Defectos conocidos

SauceDemo tiene un usuario llamado problem_user con defectos intencionales. Estos escenarios verifican el comportamiento correcto, por lo que fallan. En el archivo de features están marcados con @known_bug_ y el ID del bug.

El hook en conftest.py marca estos escenarios como fallas esperadas (xfail) en modo estricto:

- Mientras el defecto exista, el test falla y el pipeline se mantiene en verde.
- Si el defecto se corrige, el test pasa y el pipeline falla, por lo que el escenario debe revisarse y actualizarse.

El mismo enfoque se usa en mi proyecto de testing de API, donde los defectos conocidos se mantienen visibles en el reporte.

## Evidencia de fallas

Cuando un test falla, Playwright guarda una captura de pantalla, un video y un trace en la carpeta test-results. En GitHub Actions, estos archivos se suben como artefactos, junto con el reporte HTML de cada navegador.

## Resultados

Ejecución del 2026-10-28 contra saucedemo.com: 19 tests, 16 aprobados y 3 fallas esperadas (defectos conocidos).

| Bug | Título | Severidad |
| --- | --- | --- |
| [SD-01](bugs/SD-01.md) | Todos los productos muestran la misma imagen para problem_user | Menor |
| [SD-02](bugs/SD-02.md) | El ordenamiento de productos no funciona para problem_user | Menor |
| [SD-03](bugs/SD-03.md) | problem_user no puede continuar desde el paso uno del checkout | Crítica |

## Proyectos relacionados

- [Testing manual en ParaBank](https://github.com/MTRIPODI15/manual_test_case)
- [Testing de API en Restful-Booker](https://github.com/MTRIPODI15/booker-api-testing)

## Autor

Matias Tripodi – QA Engineer | Analista Funcional – Banca y Fintech | Email: matiasrtripodi@gmail.com
