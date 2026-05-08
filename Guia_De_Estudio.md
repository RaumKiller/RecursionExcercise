# Guía Definitiva: Construcción y Sustentación de Ejercicios de Recursividad

¡Hola parcero! Como Ingeniero de Sistemas, preparé esta guía para que no solo construyas tu ejercicio en Jupyter Notebook sin problemas, sino que también llegues a la sustentación preparado para responder cualquier pregunta y saques este proyecto adelante con todo.

Al final, entenderás perfectamente cómo se desarrollará el código, cómo medir tiempos y cómo explicar las benditas complejidades de Big-O.

---

## 1. ¿Qué es Jupyter Notebook? (Lo que debes saber para empezar)
No te asustes por el nombre. Jupyter Notebook no es un IDE complicado (como Eclipse o Visual Studio). Míralo simplemente como un **documento interactivo**.
- Tiene **Celdas de Texto (Markdown):** Aquí escribes teoría, tus análisis de complejidad y tus conclusiones (es como un documento de Word).
- Tiene **Celdas de Código (Python):** Aquí escribes tu código y, al darle "Run" (Ejecutar), ves el resultado inmediatamente debajo de la celda.

**¿Cómo construiremos la entrega?**
1. Una celda de texto con el título del Punto 1.
2. Celdas de código para tus funciones iterativas y recursivas.
3. Celdas de código usando `timeit` para medir tiempos.
4. Una celda de texto en donde escribiremos el "Análisis Asintótico" defendiendo los resultados.
*(Repetiremos lo mismo para el Punto 2).*

---

## 2. Rúbrica de Construcción: Paso a Paso

### Punto 1: El "Misterio" (La suma regresiva)
**¿Qué hace el código original en Java?**
El código toma un número `z` (ejemplo: 6) y usa un ciclo `for` para sumar todos los números hasta 1. O sea: `6 + 5 + 4 + 3 + 2 + 1 = 21`.

**Paso a paso en Jupyter:**
1. **Crear Función Iterativa en Python:** Traduciremos el ciclo `for` de Java usando un bucle `for` de Python (con `range` o un ciclo `while`).
2. **Crear Función Recursiva en Python:**
   - La recursividad es cuando la función se llama a sí misma para crear un lazo.
   - Si `z = 0`, retorna 0 (Éste es tu **Caso Base**, lo que frena el lazo infinito).
   - De lo contrario, retorna el número actual `z` sumado al resultado de llamar a la función nuevamente para `z - 1`.
3. **Medir el tiempo 10,000,000 de veces:**
   - Usaremos la librería nativa de Python `timeit`.
   - Le diremos: *"Ejecuta la versión iterativa 10 millones de veces y dame el tiempo. Luego haz lo mismo con la recursiva"*.

---

### Punto 2: Suma de Posiciones en un Array
**¿Qué nos piden?**
Nos dan un arreglo `[3, 9, 7, 3, 8, 3]`. Hay que buscar un valor específico (en este caso el `3`), ver en qué índices o posiciones está, y sumar **esas posiciones**.
- El `3` está en la posición 0, también en la posición 3, y por último en la posición 5.
- La suma de posiciones es: `0 + 3 + 5 = 8`.

**Paso a paso en Jupyter:**
1. **Enfoque Iterativo:** Un ciclo `for` en Python que recorra todo el arreglo y use un `if` para encontrar los números iguales a 3. Cada vez que encuentre uno, suma la posición `i` a un acumulador.
2. **Enfoque Recursivo:**
   - **Caso base:** Ocurre si el índice actual llegó al final del arreglo. Si es así, retorna 0.
   - **Llamada recursiva:** Comprueba si el número en el subíndice actual es 3. Si lo es, guarda el índice. Luego retorna ese valor guardado más una llamada a sí mismo avanzando el índice (`indice + 1`).
3. **Medición del tiempo:** Igual que en el punto 1 usando `timeit` para 10 millones de repeticiones.

---

## 3. Guía de Sustentación (El Análisis de Complejidad)

Para la sustentación (la defensa), el profesor te va a preguntar sí o sí cómo se relacionan los tiempos obtenidos con tu Análisis Asintótico (Big-O, Big-Omega, Big-Theta).

Aquí está lo que debes explicar (y lo que pondremos en el documento Jupyter):

### Análisis Asintótico para Ambos Ejercicios
Resulta que en los dos ejercicios, siempre recorres **todo** desde un punto inicial hasta un límite:
- En el primero, cuentas desde un número `z` hasta 0.
- En el segundo, recorres por completo el arreglo (de longitud `n`). Nunca puedes parar a la mitad porque necesitas sumar *todas* las posiciones en donde esté el elemento.

Por esto, la complejidad de ambos ejercicios se define por cuántos elementos hay que recorrer (llamado `n`):
- **T(n) = n pasos (apróx).** Esto es crecimiento lineal.
- **Big O (Peor Caso): $O(n)$** -> A lo sumo, mi algoritmo da $n$ pasos.
- **Big Omega (Mejor Caso): $\Omega(n)$** -> Aún en el evento más favorable (el mejor caso), me toca recorrer los $n$ pasos.
- **Big Theta (Comportamiento Exacto): $\Theta(n)$** -> Como los límites superior e inferior coinciden, la respuesta más estricta a la complejidad en este programa es $\Theta(n)$.

**¡Ojo con esta pregunta clave en la sustentación!**
*Profesor:* "Si teóricamente el algoritmo Iterativo y el Recursivo tienen la misma complejidad $\Theta(n)$, ¿por qué el tiempo arrojado por `timeit` fue mayor en el recursivo?"
*Tu respuesta (Como todo un ingeniero):*
> "Profesor, aunque asintóticamente ambos algoritmos crecen a un ritmo lineal $\Theta(n)$, en la práctica la medición medible es distinta. En Python, la recursividad exige guardar el estado en la 'Pila de Llamadas' (Call Stack) por cada iteración, lo que suma un costo de tiempo extra en la creación y administración del entorno de la función y de la memoria constante. Por ende, la versión iterativa siempre ejecutará mucho menos instrucciones en el procesador por pasada y nos da un menor tiempo final en nuestro cronómetro para los mismos 10 millones de ejecuciones."

---

## 4. Siguiente Paso
Si quieres que escriba la estructura exacta de código de Python en un archivo de Jupyter `.ipynb` para que lo ejecutes hoy mismo, avísame y yo me encargo de armarlo por completo y dejártelo listo, o si prefieres lo probamos acá. ¡Mucha suerte con el inicio de este montaje!
