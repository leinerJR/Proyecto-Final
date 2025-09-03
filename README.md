# 🗺️ Grafo de Barrios y Calles en JavaScript

Este proyecto implementa un **grafo** para simular una ciudad compuesta por **barrios** (nodos) y **calles** (aristas).  
Permite agregar, eliminar y conectar barrios, además de encontrar caminos más cortos usando algoritmos como **BFS** y **Dijkstra**.

---

## **📌 Descripción General**

Un **grafo** es una estructura de datos que representa **elementos** (nodos) y sus **relaciones** (aristas).  
En este caso:

- Cada **barrio** es un nodo.
- Cada **calle** es una conexión entre dos barrios.
- Las calles pueden tener **pesos** que representan distancia, tiempo u otros costos.
- Incluye métodos para:
  - Agregar y eliminar barrios o calles.
  - Verificar conexiones.
  - Encontrar el **camino más corto**.
  - Determinar el barrio más conectado.

---

## **🧩 Explicación de las Funciones**

### **1. `constructor()`**
Crea un objeto para almacenar la lista de **barrios** y sus **calles**.  
Cada barrio tendrá un arreglo con las calles que lo conectan.

---

### **2. `agregarBarrio(barrio)`**
- Verifica si el barrio existe.
- Si no existe, lo crea en la lista de adyacencia.
- Inicializa su lista de calles como un arreglo vacío.

---

### **3. `agregarCalle(a, b, peso = 1)`**
- Conecta dos barrios **a** y **b** con una calle.
- El **peso** es opcional y puede representar la distancia.
- Agrega la conexión en **ambos sentidos** porque el grafo es **bidireccional**.

---

### **4. `eliminarBarrio(barrio)`**
- Elimina un barrio de la ciudad.
- También borra todas las calles que lo conectaban con otros barrios.

---

### **5. `existeConexion(a, b)`**
- Verifica si dos barrios tienen una **calle directa**.
- Devuelve `true` si existe, `false` en caso contrario.

---

### **6. `bfs(origen, destino)`**  
**Algoritmo de búsqueda en anchura (Breadth-First Search)**

- Busca el **camino más corto** entre dos barrios cuando **todas las calles tienen el mismo peso**.
- Usa una **cola** para recorrer los barrios **nivel por nivel**.
- Marca los barrios visitados para evitar bucles.
- Devuelve el **camino recorrido** como un arreglo.

---

### **7. `dijkstra(origen, destino)`**  
**Algoritmo de Dijkstra**

- Encuentra el **camino más corto** teniendo en cuenta **pesos diferentes** en las calles.
- Calcula la **distancia mínima** desde el origen a todos los barrios.
- Usa una tabla para almacenar:
  - **Distancia mínima** encontrada.
  - **Barrio previo** para reconstruir el camino.
- Devuelve un arreglo con el **camino más eficiente**.

---

### **8. `barrioMasConectado()`**
- Recorre todos los barrios.
- Cuenta cuántas calles tiene cada uno.
- Devuelve el **barrio con más conexiones** y la cantidad de calles.

---

### **9. `cerrarCalle(a, b)`**
- Elimina una **calle específica** entre dos barrios.
- Actualiza las listas de ambos barrios para que ya no aparezcan conectados.

---

## **🧪 Ejemplos de Uso**

- **Buscar camino más corto sin pesos:**  
  Utiliza **BFS** para encontrar la ruta más corta.
- **Buscar camino más corto con pesos:**  
  Usa **Dijkstra** para encontrar el recorrido más eficiente.
- **Saber si dos barrios están conectados:**  
  Usa `existeConexion(a, b)`.
- **Cerrar calles o eliminar barrios:**  
  Permite modificar dinámicamente la ciudad.

---

## **📊 Resumen de Funcionalidades**

| Método                | Descripción                                              |
|----------------------|------------------------------------------------------|
| `agregarBarrio()`    | Agrega un nuevo barrio a la ciudad.                  |
| `agregarCalle()`     | Conecta dos barrios con una calle y peso opcional.   |
| `eliminarBarrio()`   | Elimina un barrio y sus calles.                      |
| `existeConexion()`   | Verifica si existe una calle directa entre dos barrios. |
| `bfs()`              | Encuentra el camino más corto **sin pesos**.        |
| `dijkstra()`         | Encuentra el camino más corto **con pesos**.        |
| `barrioMasConectado()` | Devuelve el barrio con más calles conectadas.      |
| `cerrarCalle()`      | Cierra una calle entre dos barrios.                  |

---

## **🚀 Conclusión**

Este proyecto muestra cómo manejar un **grafo** en JavaScript de forma eficiente.  
Permite:

- Modelar barrios y calles de forma realista.
- Calcular rutas óptimas usando **BFS** y **Dijkstra**.
- Gestionar barrios y calles dinámicamente.

Es ideal para aprender **estructuras de datos** y **algoritmos de grafos**.

---
