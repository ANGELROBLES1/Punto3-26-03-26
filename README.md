# Punto3-26-03-26
# Analisis-Sintactico-Descendente

## Requerimientos

### 1. Archivos necesarios

El programa requiere los siguientes archivos organizados en carpetas, cada una correspondiente a una gramática:

```
GramaticaAmbigua/
 ├── Expr1.g4
 ├── entrada.txt

GramaticaPrecedencia/
 ├── Expr2.g4
 ├── entrada.txt

GramaticaAsociatividad/
 ├── Expr3.g4
 ├── entrada.txt

GramaticaParentesis/
 ├── Expr4.g4
 ├── entrada.txt
```

Cada archivo `entrada.txt` contiene una expresión que será evaluada por el analizador sintáctico.

---

### 2. Abrir la terminal
---

### 3. Navegar hasta la carpeta del programa
---
### 4. Ejecutar el programa

Para cada gramática se deben ejecutar los siguientes comandos:

```
antlr4 ExprX.g4
javac *.java
grun ExprX prog -tree entrada.txt
```

Donde `Expr` corresponde a:

* Expr1 → Gramática Ambigua
* Expr2 → Precedencia
* Expr3 → Asociatividad
* Expr4 → Paréntesis

Esto genera el analizador sintáctico y evalúa la expresión contenida en `entrada.txt`.

---

### 5. Salida del programa

El programa muestra en consola el árbol sintáctico de la expresión.

Este árbol permite analizar cómo se agrupan las operaciones según la gramática utilizada.

---

# Resultados y Análisis

## Gramática 1: Ambigua

**Entrada:**

```
a + b * c
```

**Resultado:**
El árbol sintáctico muestra múltiples posibles agrupaciones.

**Conclusión:**
La gramática es ambigua porque no define precedencia ni asociatividad, permitiendo diferentes interpretaciones de la misma expresión.
<img width="921" height="185" alt="image" src="https://github.com/user-attachments/assets/46b4c6b9-62b0-47a6-bafc-18c6214aa7bc" />

---

## Gramática 2: Precedencia

**Entrada:**

```
a + b * c
```

**Resultado:**
El árbol agrupa primero `b * c`.

**Conclusión:**
La precedencia está definida por la estructura de la gramática, donde la multiplicación (`*`) tiene mayor prioridad que la suma (`+`).
<img width="921" height="138" alt="image" src="https://github.com/user-attachments/assets/8ee4d4d6-d289-4399-828b-c2145500b4d5" />

---

## Gramática 3: Asociatividad

**Entrada:**

```
a + b + c
```

**Resultado:**
El árbol se agrupa como `(a + b) + c`.

**Conclusión:**
La recursión izquierda en la gramática produce asociatividad izquierda.
<img width="921" height="192" alt="image" src="https://github.com/user-attachments/assets/aab36720-32a0-46a2-8ca9-58540ce4c550" />

---

## Gramática 4: Paréntesis

**Entrada:**

```
(a + b) * c
```

**Resultado:**
Se evalúa primero `(a + b)`.

**Conclusión:**
Los paréntesis modifican la precedencia natural de los operadores.
<img width="921" height="105" alt="image" src="https://github.com/user-attachments/assets/0de9e907-a1c7-417c-8b23-5a053f538659" />

---

# Comparación

En el análisis sintáctico descendente, la precedencia y la asociatividad se definen directamente en la estructura de la gramática

---

# Evidencia de ejecución

Las siguientes imágenes muestran la ejecución del programa en cada una de las gramáticas:

* Gramática Ambigua
* Gramática de Precedencia
* Gramática de Asociatividad
* Gramática con Paréntesis
---
