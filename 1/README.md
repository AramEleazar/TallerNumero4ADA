# Taller de Grafos - Análisis y Diseño de Algoritmos

**Estudiantes:** Romario Huamni Paccaya  

---

## Ejercicio 1: Red Social Básica (BFS)

### 1. Explicación del Enfoque
El objetivo es encontrar amigos que están a **N** grados de separación de un usuario inicial en una red social. 

Para resolverlo, se modeló la red como un grafo no dirigido y se implementó el algoritmo **BFS** o Búsqueda en Anchura.
* **Grafo:** Se usa un `map[string][]string`.
* **Algoritmo:** Utilizamos una cola (FIFO) para explorar el grafo por capas  . Cada nivel representa un grado de separación.
* **Datos:** Se implementó código encargado de leer archivos **.gml** y construir el grafo.

### 2. Análisis de Complejidad

* **Temporal:** En el peor de los casos, el BFS visita cada vértice una vez **(V)** y, por consecuencia, revisa cada arista **(E)** una sola vez. Lo que resulta en una complejidad de **O(V + E)**

* **Espacial:** Se necesita espacio para almacenar el grafo completo y vaariables auxiliares como el mapa de **visitado** y la cola. Todo ello resulta en una complejidad de **O(V + E)**.

### 3. Instrucciones de Ejecución

**Requisitos:** Tener instalado Go y el archivo **karate.gml** en la carpeta **ejercicio01**.

**Comandos:**

Desde la raíz del proyecto (`taller-grafos/`):

```bash
# Ejecutar el programa principal
go run ./ejercicio01/main.go

# Ejecutar los tests unitarios
go test -v ./ejercicio01
```

### 4. Casos de Prueba Incluidos
Los tests en **main_test.go** verifican la lógica del algoritmo BFS usando un grafos de ejemplos ya incluidos en el código:

* **Grado 0:** El usuario debe encontrarse a sí mismo.

* **Grado 1:** Debe encontrar solo a los amigos directos.

* **Grado 2:** Debe encontrar amigos de amigos sin repeticiones y excluyendo al usuario incial.

* **Grado Inalcanzable:** Si N es mayor al tamaño de la red, debe retornar lista vacía.

* **Nodo Inexistente:** Manejo de error si el usuario inicial no existe, no retorna nada.