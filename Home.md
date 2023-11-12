Programación Funcional y Reactiva Trabajo de consulta
Higher Order Functions
Objetivos
Aplicar los conocimientos sobre funciones de orden superior. Enviar una función como parámetro.
Descripción
Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese método estable lo siguiente:
∫
�
�
�
(
�
)
�
�
≈
�
−
�
6
[
�
(
�
)
+
4
�
(
�
ˉ
)
+
�
(
�
)
]
∫ 
a
b
​
 f(x)dx≈ 
6
b−a
​
 [f(a)+4f( 
x
ˉ
 )+f(b)]
En donde:
�
ˉ
=
�
+
�
2
x
ˉ
 = 
2
a+b
​
 
Un ejemplo de aproximación es el siguiente:
∫
5
3
(
−
�
2
+
8
�
−
12
)
�
�
≈
7.33
∫ 
5
3
​
 (−x 
2
 +8x−12)dx≈7.33
Utilizando los conceptos expuestos anteriormente debe:
Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función. Se recomienda analizar lo siguiente:
El tipo de dato que devolverá la función integracion
¿Cuáles son los parámetros que recibe la función?
Aproxima el valor de las siguientes integrales definidas usando la función integracion creada en el paso 1.
$\int_{5}^{3}(-x^2 + 8x - 12)dx \approx 7.33$
$\int_{2}^{0}3x^2dx \approx 8$
$\int_{1}^{-1}(x + 2x^2 - x^3 + 5x^4)dx \approx 3.333$
$\int_{2}^{1}\frac{2x + 1}{x^2 + x}dx \approx 1.09861$
$\int_{1}^{0}e^xdx \approx 1.71828$
$\int_{3}^{2}\frac{1}{x-1}dx \approx 0.828427$
$\int_{1}^{0}\frac{1}{1+x^2}dx \approx 0.785398$
Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:
�
�
�
�
�
=
∣
�
�
�
�
�
�
�
�
�
�
�
�
�
−
�
�
�
�
�
�
�
�
�
�
�
�
�
∣
error=∣valorEsperado−valorObtenido∣
Para calcular el error, debes elaborar una función que haga el cálculo respectivo.
Fecha de entrega
La fecha de entrega será la semana 6, deberán buscar a su docente y presentar el trabajo, el mismo que debe incluir una breve documentación (Wiki del repositorio) y el código fuente que usaron. Todo esto debe estar ubicado en un proyecto de GitHub.