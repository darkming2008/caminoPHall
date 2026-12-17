# Camino del Norte P.H. · App de predios y cuotas (cifrada)

Aplicación HTML autocontenida de uso interno del Consejo y la Administración.
Los datos personales viven **cifrados** (AES-256-GCM, clave derivada con PBKDF2-SHA256, 600.000 iteraciones) dentro de `index.html`. Sin la clave no hay datos legibles.

- **Repositorio privado.** No lo haga público.
- **Dos roles, dos claves.** Administrador (todo: editar, exportar, versionar) y Consulta (solo lectura; cédulas, correos y teléfonos enmascarados; sin exportar ni imprimir).
- **Sin red.** La página bloquea toda conexión saliente (CSP), no usa servicios externos y se bloquea tras 10 minutos sin uso.
- **Versiones.** El administrador guarda una versión desde la pestaña «Versiones»: se descarga un `index.html` nuevo; se reemplaza en este repositorio y se sube con commit.
- **Claves.** No están en el repositorio. Guárdelas en un gestor de claves y cámbielas al recibir la app.

Nunca suba a este repositorio archivos con datos sin cifrar (CSV, JSON, Excel).
