# Programación Funcional y Reactiva Trabajo de consulta

## Higher Order Functions

### Objetivos

Aplicar los conocimientos sobre funciones de orden superior. Enviar una función como parámetro.

### Descripción

Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese método estable lo siguiente:

$$\int_{a}^{b}f(x)dx \approx \frac{b-a}{6}[f(a) + 4f(\bar{x}) + f(b)]$$

En donde:

$$\bar{x} = \frac{a+b}{2}$$

Un ejemplo de aproximación es el siguiente:

$$\int_{5}^{3}(-x^2 + 8x - 12)dx \approx 7.33$$

Utilizando los conceptos expuestos anteriormente debe:

1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función. Se recomienda analizar lo siguiente:
   1. El tipo de dato que devolverá la función integracion

   El tipo de dato que devolverá la función "integracion" es un valor de tipo Double, ya que el resultado de la integración es un número real.

   2. ¿Cuáles son los parámetros que recibe la función?
   Los parámetros que recibe la función "integracion" son 3:

   Una función que representa la función a integrar.

   Un valor de tipo Double que representa el límite inferior de la integral.

   Un valor de tipo Double que representa el límite superior de la integral.

2. Aproxima el valor de las siguientes integrales definidas usando la función integracion creada en el paso 1.
   1. $\int_{5}^{3}(-x^2 + 8x - 12)dx \approx 7.33$
   2. $\int_{2}^{0}3x^2dx \approx 8$
   3. $\int_{1}^{-1}(x + 2x^2 - x^3 + 5x^4)dx \approx 3.333$
   4. $\int_{2}^{1}\frac{2x + 1}{x^2 + x}dx \approx 1.09861$
   5. $\int_{1}^{0}e^xdx \approx 1.71828$
   6. $\int_{3}^{2}\frac{1}{x-1}dx \approx 0.828427$
   7. $\int_{1}^{0}\frac{1}{1+x^2}dx \approx 0.785398$

3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:

$$error = |valorEsperado - valorObtenido|$$

Para calcular el error, debes elaborar una función que haga el cálculo respectivo.

### Fecha de entrega

La fecha de entrega será la semana 6, deberán buscar a su docente y presentar el trabajo, el mismo que debe incluir una breve documentación (Wiki del repositorio) y el código fuente que usaron. Todo esto debe estar ubicado en un proyecto de GitHub.

