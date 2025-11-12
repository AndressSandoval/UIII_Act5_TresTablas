# TODO: Implementar Tabla de Ventas

## Información Recopilada
- Modelo `Venta` ya existe en `models.py` con relaciones a `Cliente` y `Empleado`.
- Vistas, URLs y templates para clientes y empleados están implementados.
- Botones de ventas en `inicio.html` y `navbar.html` tienen alerts; necesitan URLs reales.
- No modificar código existente de clientes ni empleados.

## Plan
- Agregar vistas en `views.py`: `agregar_venta`, `ver_ventas`, `actualizar_venta`, `borrar_venta`.
- Agregar URLs en `urls.py` para ventas.
- Crear templates: `agregar_venta.html`, `ver_ventas.html`, `actualizar_venta.html`, `borrar_venta.html`.
- Actualizar `inicio.html`: cambiar href de botones de ventas.
- Actualizar `navbar.html`: cambiar href en dropdown de ventas.

## Archivos Dependientes
- `app_Videojuegos/views.py`: Agregar funciones de vistas para ventas.
- `app_Videojuegos/urls.py`: Agregar paths para ventas.
- Templates nuevos en `app_Videojuegos/templates/cliente/`: agregar_venta.html, ver_ventas.html, actualizar_venta.html, borrar_venta.html.
- `app_Videojuegos/templates/cliente/inicio.html`: Modificar botones.
- `app_Videojuegos/templates/cliente/navbar.html`: Modificar dropdown.

## Pasos de Seguimiento
- [ ] Agregar vistas en views.py.
- [ ] Agregar URLs en urls.py.
- [ ] Crear template agregar_venta.html.
- [ ] Crear template ver_ventas.html.
- [ ] Crear template actualizar_venta.html.
- [ ] Crear template borrar_venta.html.
- [ ] Actualizar inicio.html.
- [ ] Actualizar navbar.html.
- [ ] Probar funcionalidad.
