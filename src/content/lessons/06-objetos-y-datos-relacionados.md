---
number: 6
title: "Objetos y datos relacionados"
summary: "Agrupa propiedades en objetos y combina arreglos, ciclos y funciones para trabajar con estudiantes y sus notas."
status: published
topics: [JavaScript, Python, C++, Java, Objetos, Propiedades, Arreglos, Funciones]
---

Un arreglo reúne varios valores. Un objeto permite describir una misma entidad mediante propiedades con nombre: por ejemplo, el nombre, la edad y las notas de un estudiante.

## 1. Agrupar datos en un objeto

```javascript
let estudiante = {
  nombre: "Ana",
  edad: 20,
  activo: true
};

console.log(estudiante.nombre);
console.log(estudiante.edad);
console.log(estudiante.activo);
```

**Salida esperada:**

```text
Ana
20
true
```

Las llaves delimitan el objeto. Cada propiedad tiene un nombre y un valor separados por dos puntos; las comas separan las propiedades. Un objeto puede reunir valores de distintos tipos porque cada propiedad describe un aspecto diferente.

Guarda cada ejemplo de JavaScript por separado en `objetos.js` y ejecútalo desde la carpeta del archivo:

```powershell
node objetos.js
```

Los bloques son independientes: reemplaza el contenido del archivo para probar cada uno sin mezclar declaraciones repetidas.

## 2. Consultar y modificar propiedades

Puedes acceder a una propiedad con un punto o con corchetes. Los corchetes permiten usar una variable que contiene el nombre de la propiedad:

```javascript
let producto = { nombre: "Cuaderno", precio: 5000, disponible: true };
let propiedad = "precio";

console.log(producto.nombre);
console.log(producto[propiedad]);

producto.precio = 4500;
producto.stock = 8;

console.log(producto.precio);
console.log(producto.stock);
console.log(producto.categoria);
```

**Salida esperada:**

```text
Cuaderno
5000
4500
8
undefined
```

La asignación cambia `precio` y agrega la propiedad `stock`, que antes no existía. Consultar una propiedad inexistente devuelve `undefined` en JavaScript; no significa que el valor sea cero. Revisa la escritura: `precio` y `Precio` son nombres diferentes.

`producto.propiedad` buscaría literalmente una propiedad llamada `propiedad`; `producto[propiedad]` usa el texto guardado en la variable, en este caso `"precio"`.

## 3. Un objeto puede contener un arreglo

```javascript
let estudiante = {
  nombre: "Ana",
  notas: [4, 3, 5]
};

console.log(estudiante.notas[0]);
estudiante.notas.push(4);
console.log(estudiante.notas.length);
console.log(estudiante.notas[3]);
```

**Salida esperada:**

```text
4
4
4
```

`estudiante.notas` obtiene el arreglo y `[0]` consulta su primer elemento. `push` agrega otra nota al final; después hay cuatro notas y la última está en el índice `3`.

## 4. Funciones que reciben objetos

Una función puede recibir un objeto como argumento y leer sus propiedades:

```javascript
function calcularPromedio(estudiante) {
  if (estudiante.notas.length === 0) {
    return null;
  }

  let suma = 0;
  for (let i = 0; i < estudiante.notas.length; i++) {
    suma = suma + estudiante.notas[i];
  }
  return suma / estudiante.notas.length;
}

let ana = { nombre: "Ana", notas: [4, 3, 5] };
let luis = { nombre: "Luis", notas: [] };

console.log(calcularPromedio(ana));
console.log(calcularPromedio(luis));
```

**Salida esperada:**

```text
4
null
```

`estudiante` es el parámetro; `ana` y `luis` son los argumentos de las llamadas. Aquí `null` indica que todavía no se puede calcular un promedio, porque no hay notas. Así evitamos dividir entre cero.

La función espera objetos con una propiedad `notas` que sea un arreglo de números. No basta con que cualquier valor sea un objeto: debe tener los datos que utiliza la función.

## 5. Arreglos de objetos

Un arreglo también puede guardar varios objetos. Cada objeto describe un estudiante y el ciclo visita uno por uno:

```javascript
let estudiantes = [
  { nombre: "Ana", promedio: 4 },
  { nombre: "Luis", promedio: 2 },
  { nombre: "Sara", promedio: 3 }
];

let aprobados = 0;
for (let i = 0; i < estudiantes.length; i++) {
  let estudiante = estudiantes[i];
  console.log(estudiante.nombre + ": " + estudiante.promedio);
  if (estudiante.promedio >= 3) {
    aprobados = aprobados + 1;
  }
}
console.log(aprobados);
```

**Salida esperada:**

```text
Ana: 4
Luis: 2
Sara: 3
2
```

Para este ejemplo, se aprueba con un promedio mayor o igual que `3`, en una escala de `0` a `5`. `estudiantes[i]` selecciona el objeto; `.nombre` y `.promedio` consultan sus propiedades.

## 6. Cuidado al compartir un objeto

Asignar un objeto a otra variable no crea una copia independiente:

```javascript
let original = { nombre: "Ana", edad: 20 };
let otroNombre = original;

otroNombre.edad = 21;
console.log(original.edad);
```

**Salida esperada:** `21`.

Las dos variables hacen referencia al mismo objeto. Lo mismo importa al pasar un objeto a una función: si la función modifica sus propiedades, el cambio también se observa desde fuera. La función `calcularPromedio` del ejemplo anterior solo lee datos y no los modifica.

## 7. Representar el mismo dato en otros lenguajes

Estos ejemplos agrupan un nombre y una edad. No todos usan el mismo mecanismo: Python utiliza aquí un diccionario, C++ una estructura y Java una clase. Son formas de representar datos relacionados; no significa que tengan exactamente el mismo comportamiento que un objeto literal de JavaScript.

### Python

Guarda el ejemplo como `objetos.py`:

```python
estudiante = {"nombre": "Ana", "edad": 20}
print(estudiante["nombre"])
estudiante["edad"] = 21
print(estudiante["edad"])
```

Ejecuta `python objetos.py` o `py objetos.py`. En este diccionario se accede a los datos mediante claves entre corchetes.

### C++

Guarda el ejemplo como `objetos.cpp`:

```cpp
#include <iostream>
#include <string>

struct Estudiante {
    std::string nombre;
    int edad;
};

int main() {
    Estudiante estudiante{"Ana", 20};
    std::cout << estudiante.nombre << '\n';
    estudiante.edad = 21;
    std::cout << estudiante.edad << '\n';
}
```

Compila y ejecuta con MinGW/GCC:

```powershell
g++ -std=c++11 objetos.cpp -o objetos.exe
.\objetos.exe
```

### Java

Guarda el ejemplo como `Objetos.java`:

```java
public class Objetos {
    static class Estudiante {
        String nombre;
        int edad;
    }

    public static void main(String[] args) {
        Estudiante estudiante = new Estudiante();
        estudiante.nombre = "Ana";
        estudiante.edad = 20;
        System.out.println(estudiante.nombre);
        estudiante.edad = 21;
        System.out.println(estudiante.edad);
    }
}
```

Compila con `javac Objetos.java` y ejecuta con `java Objetos`. Aquí `new Estudiante()` crea un objeto de la clase `Estudiante`; estudiaremos clases y sus responsabilidades con más detalle al abordar POO.

**Salida esperada en los tres lenguajes:**

```text
Ana
21
```

## 8. Práctica

Resuelve en JavaScript y prueba cada ejercicio por separado. Identifica qué datos son propiedades, cuáles son elementos de un arreglo y qué recibe cada función. Predice el resultado antes de ejecutar.

1. **Describir un libro.** Crea un objeto con `titulo`, `autor` y `paginas`. Usa `"El principito"`, `"Antoine de Saint-Exupéry"` y `96`. Muestra el título y las páginas. **Resultado esperado:** `El principito` y `96`.
2. **Actualizar un precio.** Crea `{ nombre: "Lápiz", precio: 1000 }`, cambia el precio a `1200` y agrega `stock: 5`. **Resultado esperado:** precio `1200` y stock `5`.
3. **Acceso con una variable.** Con `{ nombre: "Ana", edad: 20 }` y `campo = "edad"`, consulta el dato usando corchetes. **Resultado esperado:** `20`.
4. **Agregar una nota.** Con `{ nombre: "Luis", notas: [2, 3] }`, agrega `4`. **Resultado esperado:** notas `[2, 3, 4]`, longitud `3` y última nota `4`.
5. **Calcular un total.** Define `calcularTotal(producto)` usando sus propiedades `precio` y `cantidad`. **Prueba:** `{ precio: 1500, cantidad: 4 }` devuelve `6000`; una cantidad de `0` devuelve `0`.
6. **Comprobar disponibilidad.** Define `hayStock(producto)` que devuelva si `stock` es mayor que cero. **Pruebas:** `{ stock: 3 }` devuelve `true`; `{ stock: 0 }` devuelve `false`.
7. **Promediar notas.** Usa `calcularPromedio` con `{ nombre: "Sara", notas: [3, 4, 5] }` y otro estudiante sin notas. **Resultados esperados:** `4` y `null`.
8. **Sumar un carrito.** Define `sumarCarrito(productos)`, que recorra los objetos y sume `precio * cantidad`. **Prueba:** `[{ precio: 1000, cantidad: 2 }, { precio: 500, cantidad: 3 }]` devuelve `3500`; `[]` devuelve `0`.
9. **Buscar por nombre.** Define `buscarEstudiante(estudiantes, nombre)`, que devuelva el primer objeto cuyo nombre coincida o `null` si no existe. **Pruebas:** con `[{ nombre: "Ana" }, { nombre: "Luis" }]`, buscar `"Luis"` devuelve el segundo objeto y buscar `"Sara"` devuelve `null`; un arreglo vacío devuelve `null`.
10. **Detectar un cambio compartido.** Crea `persona = { edad: 20 }`, asigna `otraPersona = persona` y cambia `otraPersona.edad` a `30`. Predice y comprueba `persona.edad`. **Resultado esperado:** `30`; explica por qué no son dos objetos independientes.

El siguiente paso puede ser organizar datos y operaciones mediante clases, diferenciando una clase de los objetos que se crean a partir de ella.
