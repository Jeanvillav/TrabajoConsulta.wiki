Programación Funcional y
Reactiva
Trabajo de consulta
Higher Order Functions
Objetivos:
- Aplicar los conocimientos sobre funciones de orden superior.
- Enviar una función como parámetro.
Descripción:
Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese
método estable lo siguiente:
En donde:
 corresponde a:
Un ejemplo de aproximación es el siguiente:
Utilizando los conceptos expuestos anteriormente debe:
1. Crear una función con nombre (integracion) que use el método de Simpson para
calcular el valor aproximado de cualquier función . Se recomienda analizar lo
siguiente:
1. El tipo de dato que devolverá la función integracion
2. ¿Cuáles son los parámetros que recibe la función?
2. Aproxima el valor de las siguientes integrales definidas usando la función
integracion creada en el paso 1.
∫
b
a
f(x)d x ≅ (b − a)
f(a) + 4f(x¯) + f(b)
6
x¯ x¯ = a + b
2
I = ∫
5
3
= (−x2 + 8x − 12)d x ≅ 7.33
f(x)
1.
2.
3.
4.
5.
6.
7.
3. Calcula el error que se presenta en cada aproximación. El error es igual al valor
absoluto de la resta entre el valor esperado y el valor obtenido, así:
	 

Para calcular el error, debes elaborar una función que haga el cálculo respectivo.
Fecha de entrega
La fecha de entrega será la semana 6, deberán buscar a su docente y presentar el
trabajo, el mismo que debe incluir una breve documentación (Wiki del repositorio) y el
código fuente que usaron. Todo esto debe estar ubicado en un proyecto de GitHub.
I = ∫
5
3
(−x2 + 8x − 12)d x ≅ 7.33
I = ∫
2
0
3x2d x ≅ 8
I = ∫
1
−1
(x + 2x2 − x3 + 5x4)d x ≅ 3.333
I = ∫
2
1
2x + 1
x2 + x
d x ≅ 1.09861
I = ∫
1
0
exd x ≅ 1.71828
I = ∫
3
2
1
x − 1
d x ≅ 0.828427
I = ∫
1
0
1
1 + x2 d x ≅ 0.785398
valorEsperado − valorObtenido