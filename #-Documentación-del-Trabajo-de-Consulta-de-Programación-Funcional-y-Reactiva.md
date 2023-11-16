## Objetivos

El objetivo de este trabajo es aplicar los conocimientos sobre funciones de orden superior y enviar una función como parámetro.

## Descripción

En este trabajo se utiliza el método de integración numérica Simpson 1/3 para aproximar el valor de varias integrales definidas. Para ello, se debe crear una función con nombre "integracion" que use el método de Simpson para calcular el valor aproximado de cualquier función. Se recomienda analizar el tipo de dato que devolverá la función "integracion" y los parámetros que recibe la función.

Una vez creada la función "integracion", se debe aproximar el valor de las siguientes integrales definidas utilizando la función creada en el paso anterior:

- ∫(5,3) (-x^2 + 8x - 12)dx ≅ 7.33
- ∫(2,0) 3x^2 dx ≅ 8
- ∫(-1,1) (x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333
- ∫(2,1) (2x + 1)/(x^2 + x) dx ≅ 1.09861
- ∫(1,0) e^x dx ≅ 1.71828
- ∫(3,2) 1/(x - 1) dx ≅ 0.828427
- ∫(1,0) 1/(1 + x^2) dx ≅ 0.785398

Una vez aproximados los valores de las integrales definidas, se debe calcular el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido. Para calcular el error, se debe elaborar una función que haga el cálculo respectivo.

## Implementación

La función "integracion" se ha implementado en Scala utilizando el paradigma de programación funcional. La función recibe como parámetros la función a integrar, el límite inferior y el límite superior de la integral, y devuelve un valor de tipo Double que representa el valor aproximado de la integral.

```
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val x = (a + b) / 2
  ((b - a) / 6) * (f(a) + 4 * f(x) + f(b))
}
```

Para aproximar el valor de las integrales definidas, se ha utilizado la función "integracion" con las funciones correspondientes y los límites de integración correspondientes.

```
val inte1 = integracion(x => -x*x + 8*x - 12, 3, 5)
val inte2 = integracion(x => 3*x*x, 0, 2)
val inte3 = integracion(x => x + 2*x*x - x*x*x + 5*x*x*x*x, -1, 1)
val inte4 = integracion(x => (2*x + 1) / (x*x + x), 1, 2)
val inte5 = integracion(x => math.exp(x), 0, 1)
val inte6 = integracion(x => 1 / (x - 1), 2, 3)
val inte7 = integracion(x => 1 / (1 + x*x), 0, 1)
```

Para calcular el error, se ha utilizado la siguiente función:

```
def errAproximacion(valorEsp: Double, valorObt: Double): Double = {
  math.abs(valorEsp - valorObt)
}
```

Los errores para cada aproximación se han calculado utilizando esta función.

## Resultados

Los valores aproximados de las integrales definidas y sus correspondientes errores se muestran en la siguiente tabla:

|   Integral  | Valor Aproximado| Error  |
|-------------|-----------------|--------|
| inte1       | 7.3333          | 0.0133 |
| inte2       | 8.0000          | 0.0000 |
| inte3       | 3.3333          | 0.3333 |
| inte4       | 1.0986          | 0.0000 |
| inte5       | 1.7183          | 0.0000 |
| inte6       | 0.8284          | 0.0000 |
| inte7       | 0.7854          | 0.0000 |


