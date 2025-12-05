# React Accordion

Un acordeón es un componente que muestra u oculta contenido cuando el usuario hace clic en él. Es útil para organizar información de forma compacta.

En este tutorial aprenderás a crear un componente acordeón paso a paso.

## 1. Crea el componente básico

Primero, creamos un componente simple que recibe `children` (el contenido que se mostrará u ocultará):

```js
function Accordion({children}) {
  return (
    <div>
      {children}
    </div>
  )
}
```

**Explicación:** `children` es una prop especial en React que representa todo el contenido que colocas dentro del componente. Por ejemplo, si escribes `<Accordion><p>Hola</p></Accordion>`, entonces `children` será `<p>Hola</p>`.

## 2. Agrega el estado para controlar si está abierto o cerrado

Necesitamos recordar si el acordeón está abierto o cerrado. Para esto usamos `useState`:

```js
import { useState } from 'react';

function Accordion({children}) {
  const [abierto, setAbierto] = useState(false);

  return (
    <div>
      {children}
    </div>
  )
}
```

**Explicación de useState:**

- `useState(false)` crea una variable de estado llamada `abierto` que inicia en `false` (cerrado)
- `setAbierto` es una función que nos permite cambiar el valor de `abierto`
- Cuando llamas `setAbierto(true)`, la variable `abierto` cambia a `true`
- Cuando llamas `setAbierto(false)`, la variable `abierto` cambia a `false`
- Para cambiar al valor contrario (de `true` a `false` o viceversa), usamos: `setAbierto(abierto => !abierto)`

**Nota:** El símbolo `!` significa "no" o "lo contrario". Si `abierto` es `true`, entonces `!abierto` es `false`, y viceversa.

## 3. Agrega la funcionalidad de clic para abrir/cerrar

Ahora hacemos que al hacer clic en el componente, cambie entre abierto y cerrado:

```js
import { useState } from 'react';

function Accordion({children}) {
  const [abierto, setAbierto] = useState(false);

  return (
    <div onClick={() => setAbierto(abierto => !abierto)}>
      {children}
    </div>
  )
}
```

**Explicación:**

- `onClick` es un evento que se ejecuta cuando el usuario hace clic en el elemento
- `() => setAbierto(abierto => !abierto)` es una función que se ejecuta cuando ocurre el clic
- Esta función cambia el valor de `abierto` a su opuesto (si está `true` pasa a `false`, y si está `false` pasa a `true`)

## 4. Muestra el contenido solo cuando está abierto

Finalmente, hacemos que el contenido solo se muestre cuando `abierto` es `true`:

```js
import { useState } from 'react';

function Accordion({children}) {
  const [abierto, setAbierto] = useState(false);

  return (
    <div onClick={() => setAbierto(abierto => !abierto)}>
      {abierto && children}
    </div>
  )
}
```

**Explicación del operador &&:**

- `&&` es un operador lógico que significa "y"
- `abierto && children` funciona así:
  - Si `abierto` es `true`, entonces se muestra `children`
  - Si `abierto` es `false`, entonces no se muestra nada (React no renderiza nada)
- Esto se llama "renderizado condicional" porque el contenido se muestra solo bajo cierta condición

## 5. Usa el componente Accordion en tu aplicación

Ahora puedes usar tu componente acordeón en cualquier parte de tu aplicación:

```js
import Accordion from './Accordion';

function App() {
  return (
    <Accordion>
      <p>Este es el contenido del acordeón que solo será visible cuando esté abierto</p>
      <span>Puedo poner cualquier otro componente dentro del acordeón</span>
    </Accordion>
  )
}
```

**Cómo funciona:**

1. Al cargar la página, el acordeón está cerrado (`abierto = false`), por lo que no se ve el contenido
2. Cuando haces clic en el acordeón, `abierto` cambia a `true` y el contenido aparece
3. Si vuelves a hacer clic, `abierto` cambia a `false` y el contenido desaparece
