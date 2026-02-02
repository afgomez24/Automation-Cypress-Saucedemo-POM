# Cypress E2E Automation Framework – SauceDemo

Este proyecto es un framework de automatización E2E desarrollado con **Cypress**, aplicando mejores prácticas como el patrón **Page Object Model (POM)**, uso de **fixtures** para el manejo de datos, y una estructura modular diseñada para ser mantenible y escalable.

El flujo automatizado cubre el proceso completo de compra en la aplicación [SauceDemo](https://www.saucedemo.com/), desde el inicio de sesión hasta la validación del pedido exitoso.

## 🚀 Flujo Automatizado
1. **Login**: Autenticación de usuario con credenciales válidas.
2. **Selección de producto**: Navegación e interacción con el catálogo.
3. **Carrito de compras**: Gestión de productos seleccionados.
4. **Checkout (Paso 1)**: Llenado de formulario de información personal.
5. **Checkout (Paso 2)**: Revisión del resumen de la compra.
6. **Finalización**: Validación del mensaje de éxito ("Thank you for your order!").

## 🏛️ Arquitectura del Proyecto (POM)
La estructura se basa en la separación de la lógica de negocio y los selectores para facilitar el mantenimiento:

* **`cypress/e2e/`**: Contiene los casos de prueba, incluyendo `compra-completa.cy.js`.
* **`cypress/pages/`**: Clases que representan cada página y sus interacciones:
    * `LoginPage.js`: Acciones de inicio de sesión.
    * `InventoryPage.js`: Interacciones con el catálogo de productos.
    * `CartPage.js`: Validación y gestión del carrito.
    * `CheckoutStepOnePage.js`: Formulario de datos del cliente.
    * `CheckoutStepTwoPage.js`: Confirmación final del pedido.
* **`cypress/fixtures/`**: Manejo de datos de prueba dinámicos con `userData.json`.
* **`cypress/support/`**: Comandos personalizados (`commands.js`) y configuración global (`e2e.js`).

## ⚙️ Integración Continua (CI/CD)
El proyecto incluye un archivo **`Jenkinsfile`**, lo que permite la ejecución automatizada de las pruebas en pipelines de integración continua.

## 🛠️ Tecnologías Utilizadas
* **Cypress**: Motor de pruebas.
* **JavaScript**: Lenguaje de programación.
* **Node.js**: Entorno de ejecución.
* **Git & GitHub**: Control de versiones.

## 📦 Cómo Ejecutar el Proyecto

1. **Instalar dependencias:**
   ```bash
   npm install

2. **Ejecutar en modo interactivo (Runner):**
   ```bash  
    npx cypress open

4. **Ejecutar en modo headless (Consola):**
   ```bash
   npx cypress run


