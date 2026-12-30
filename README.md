# VERSION 2
## Mira [aquí](https://github.com/Thms-ctrl/TiendaLaSolucion) para ver la info. general del proyecto

## Changelog
El principal cambio realizado es en la estructura del código. Si vemos el código anterior, el código estaba estructurado de la siguiente forma:
```
class caja:
    │
    ├── def __init__(self, ventana):
        │
        │ #1000+ code lines
        │

if __name__ == '__main__'
    │ # code
```
Esta claramente es una muy mala práctica, o realmente un intento de POO, cuando realmente no es la forma correcta. Así que el primer cambio que he hecho fue cambiar cada función a un método real!:

Pasamos de lo anterior, a esto:

```
class caja:
│   │
│    │── def __init__(self, ventana):
│    │   │
│    │   │ #Method calls
│    │   │
│    │
│    │   def method1(args):
│    │   │ #code
│    │   │
│    │
│    │   def method2(args):
│    │   │ # code
│    │   │

if __name__ == '__main__'
    │ # code

```
### ¡Comenzando la restructuración!, ¡Hehe!
Ya no me estoy riendo mucho.

Como ya mencionado antes, hubo un cambio de estructura inmenso que trajo todavía más desafíos de los iniciales. A continuación estarán todas las correcciones y adiciones realizadas al sistema después de un muy árduo trabajo. 

### Correcciones de errores y mejoras hechas en la versión 2.1

- **Estructura POO e inicialización:** Se movieron todas las variables de estado, catálogos y lógica de construcción de la interfaz dentro de métodos propios (`variablesDeControl`, `creacionDeFrames`, `crearBanda`, `crearUIVentas`, etc.), llamándolos en orden desde `__init__`. Se corrigió el prefijo `self.` en atributos y métodos, y se sacaron `close()` y `crearBotonDeAdmin()` de anidaciones incorrectas. 

- **Base de datos y cierre seguro:**
  - Se corrigió la consulta SQL en `crearBotonDeAdmin()` (`ORDER BY fecha DESC` en lugar de `tiempo`, que no existía en la tabla `sesiones`).
  - Se aseguró la llamada a `databaseVerification()` y `crearUILogin()` en `__init__`.
  - Se agregó `self.conexion.close()` en el protocolo de cierre de la ventana para cerrar SQLite correctamente.

- **Cancelación en diálogo de cantidad:** En `añadirObjeto()`, se agregó la validación `if cantidad is None: return` para evitar un `TypeError` al cancelar `simpledialog.askinteger()`.

- **Descuento de stock en ventas múltiples:** En `factura()`, se reemplazó la actualización de un solo producto (`self.item` / `self.cantidad`) por un diccionario `self.items`, descontando correctamente el stock y sumando `kgVendidos` para todos los productos de la venta. También se añadió `actualizeStock()` para refrescar los labels en el dashboard.

- **Eliminación de productos en Ventas y Compras (`Treeview`):**
  - Se reemplazó `selection_get()` por `.item(elegido[0], 'values')` para leer correctamente el producto seleccionado en el `ttk.Treeview`.
  - En `eliminar()` (Ventas), se corrigió la resta de `self.cuenta` para descontar el subtotal (`cantidad * precio`) en lugar de la cantidad en kilogramos, se eliminó la fila visual con `.delete(elegido[0])` y se rehabilitó `self.tipoCliente` cuando la lista queda vacía.
  - En `eliminarCompra()` (Compras), se agregó la resta del subtotal a `self.gasto` y la rehabilitación de `self.tipoDistribuidor` cuando la lista queda vacía.

- **Compras y facturación:**
  - Se corrigió el nombre del cajero en la factura para usar `{self.nombre}` en lugar de un texto fijo.
  - En `factura(False)`, se validó con `if self.productosCompras:`, se reinició `self.totalCompra = 0` y se volvió a habilitar `self.tipoDistribuidor` al finalizar la compra.

- **Navegación y cierre de caja:**
  - Se actualizó `self.frameActivo.set('dashboard')` en `afterClose()` y se corrigió la referencia duplicada entre el string `self.productoEstrella` y su label (`self.lblProductoEstrella`).
  - Se agregó el binding `<Return>` al campo de inicio de sesión (`self.idEntry`).

Además de esto, ahora es posible **ver** el stock que está disponible en el sistema desde el dashboard principal. de momento, ¡eso es todo!