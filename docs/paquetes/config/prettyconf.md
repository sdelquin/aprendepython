---
icon: material/image-filter-center-focus-weak
tags:
  - Paquetes de terceros
  - Configuraciones
  - Pretty Conf
---

# Pretty Conf

![Banner](images/prettyconf/banner.jpg)
///caption
Imagen generada con Inteligencia Artificial
///

[`prettyconf`](https://prettyconf.readthedocs.io/en/latest/index.html) es un paquete Python que facilita la creación de ficheros de configuración mediante la parametrización de sus variables.

Es habitual no incluir credenciales o datos sensibles en el control de versiones de ciertos proyectos de software. Para esto hay varias soluciones, pero la que nos propone `prettyconf` es utilizar una función genérica `config()` que se encargará de recuperar estos datos bien desde _variables de entorno_ o bien desde un fichero `.env`.

## Instalación

La instalación del paquete es muy sencilla:

=== "*venv* :octicons-package-24:{.blue}"

    ```console
    $ pip install prettyconf
    ```

=== "*uv* &nbsp;:simple-uv:{.uv}"

    ```console
    $ uv add prettyconf
    ```

## Modo de uso

Su modo de uso es muy sencillo:

=== "Valor obligatorio"

    ```pycon
    >>> from prettyconf import config

    >>> PASSWD = config('PASSWORD')#(1)!
    ```
    { .annotate }
    
    1.  - Se busca `PASSWORD` en ^^variables de entorno^^ o en fichero `.env`
        - Si se encuentra, se asigna su valor a la variable `PASSWD`
        - Si no se encuentra, se eleva una excepción `UnknownConfiguration`.
    
=== "Valor opcional"

    ```pycon
    >>> from prettyconf import config

    >>> UNAME = config('USERNAME', default='guido')#(1)!
    ```
    { .annotate }
    
    1.  - Se busca `USERNAME` en ^^variables de entorno^^ o en fichero `.env`
        - Si se encuentra, se asigna su valor a la variable `UNAME`
        - Si no se encuentra, se asigna el valor por defecto `#!python 'guido'` a `UNAME`

## Ficheros .env

Aunque también existe la posibilidad de definir los valores mediate _variables de entorno_ suele ser habitual utilizar un fichero de configuración `.env` para ello.

Su estructura es realmente simple:

```ini title=".env"
USERNAME="thisisme"
PASSWORD=verycomplicated#(1)!
MESSAGE="Talk is cheap, show me the code"
```
{ .annotate }

1. Aunque podría ir sin comillas dobles, lo más fácil —para evitar errores— es ponerlas siempre.

!!! danger "Fuera de control de versiones"

    Es crucial dejar fuera del **control de versiones** el archivo `.env` mediante su inclusión en el fichero `.gitignore`.

## Conversiones

Por defecto, cualquier valor que le demos a una variable mediante `prettyconf` se interpretará como una **cadena de texto** (`#!python str`).

Pero es posible indicar [conversiones explícitas](https://prettyconf.readthedocs.io/en/latest/casts.html#builtin-casts) en la propia llamada a la función:

<div class="annotate" markdown>
| Conversión | Explicación | Valor `ITEM` | Ejemplo |
| --- | --- | --- | --- |
| `config.boolean` | Convierte a [booleano](../../fundamentos/tipos/numeros.md#booleanos)(1) | `#!python 'On'` | `#!python config(ITEM, cast=config.boolean)` :material-arrow-right-box: `#!python True`
| `config.list` | Convierte a [lista](../../fundamentos/estructuras/listas.md)(2) | `#!python 'A,B,C'` | `#!python config(ITEM, cast=config.list)` :material-arrow-right-box: `#!python ['A','B','C']`
| `config.tuple` | Convierte a [tupla](../../fundamentos/estructuras/tuplas.md)(3) | `#!python 'A,B,C'` | `#!python config(ITEM, cast=config.tuple)` :material-arrow-right-box: `#!python ('A','B','C')`
| `config.json` | Convierte a objeto Python(4) | `#!python '{"a": [1, 2], "b": [3, 4]}'` | `#!python config(ITEM, cast=config.json)` :material-arrow-right-box: `#!python {'a': [1, 2], 'b': [3, 4]}`
</div>
1. Ejemplos: `On|Off`, `1|0`, `yes|no`, `true|false`, `t|f`
2. Desde cadenas de texto separadas por **comas**.
3. Desde cadenas de texto separadas por **comas**.
4. Desde cadena de texto con objeto JSON.

!!! warning "Valores por defecto"

    Un error bastante común se produce a la hora de definir valores por defecto a los que se aplican conversiones personalizadas.

    En el siguiente <span class="example">ejemplo:material-flash:</span> definimos una lista como valor por defecto, pero quizás el resultado no es lo que realmente esperamos:

    ```pycon
    >>> config('PRUEBA', default=['a', 'b', 'c'], cast=config.list)
    ['abc']
    ```

    Lo que seguramente tendríamos que hacer es asignar el valor por defecto como una cadena de texto que ya luego el «cast» se encargará de convertir:

    ```pycon
    >>> config('PRUEBA', default='a,b,c', cast=config.list)
    ['a', 'b', 'c']
    ```

### Conversiones personalizadas

Además de las conversiones predefinidas es posible crear [conversiones personalizadas](https://prettyconf.readthedocs.io/en/latest/casts.html#custom-casts) mediante una función propia.

Por <span class="example">ejemplo:material-flash:</span>, supongamos que queremos definir una serie de credenciales de acceso a servidores, con un formato similar al siguiente:

    psf.com:guido:secret|python.org:rossum:hidden

Cada «bloque» viene separado por `|` y dentro nos vienen tres valores: dominio, nombre de usuario y contraseña. Lo que buscamos es obtener la siguiente estructura de datos (_lista de diccionarios_):

```python
[
    {
        'domain': 'psf.com',
        'username': 'guido',
        'password': 'secret',
    },
    {
        'domain': 'python.org',
        'username': 'rossum',
        'password': 'hidden',
    },
]
```

Para ello tendremos que crear una clase que realice esta conversión:

```pycon
>>> from prettyconf.casts import AbstractCast

>>> class Credentials(AbstractCast[list[dict]]):
...     def __call__(self, value, block_sep='|', field_sep=':') -> list[dict]:
...         result = []
...         for block in value.split(block_sep):
...             domain, username, password = block.split(field_sep)
...             data = {'domain': domain, 'username': username, 'password': password}
...             result.append(data)
...         return result
...
```

Y ahora podríamos probar nuestro nuevo conversor:

```pycon
>>> data = 'psf.com:guido:secret|python.org:rossum:hidden'

>>> config('CREDENTIALS', default=data, cast=Credentials())
[{'domain': 'psf.com', 'username': 'guido', 'password': 'secret'},
 {'domain': 'python.org', 'username': 'rossum', 'password': 'hidden'}]
```
