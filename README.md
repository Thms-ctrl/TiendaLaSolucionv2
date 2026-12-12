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