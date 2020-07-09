
* **Librería JUnit (Java)**

JUnit es la herramienta de testing automatizado más popular para Java, seguido de TestNG. Se encuentra completamente integrado en los IDEs más utilizados. JUnit puede utilizarse para cualquier tipo de testing automatizado y no solo para pruebas unitarias. [1]

El concepto fundamental en estas herramientas es el caso de prueba (test case), y la suite de prueba (test suite). Los casos de prueba son clases o módulos que disponen de métodos para probar los métodos de una clase o módulo concreta/o. Así, para cada clase que quisiéramos probar definiríamos su correspondiente clase de caso de prueba. Mediante las suites podemos organizar los casos de prueba, de forma que cada suite agrupa los casos de prueba de módulos que están funcionalmente relacionados. [2]

Un algoritmo puede verificarse con prueba unitaria si: 
1. Es observable (diferente de tipo void, es decir tiene return) 
2. Es aislado (no obtiene datos de fuente externas como: base de datos o archivos, o de infraestructura como: fecha, hora; solo de sus parámetros). [3]
Proporciona la estructura base sobre la cual implementar los tests, en la cual se apoyan otras herramientas más complejas, como puede ser Mockito o JMockit, una herramienta mucho más completa. 
Los test de JUnit se implementan muy fácilmente. Se utilizan clases POJO, normalmente marcadas con el sufijo «Test». Cada método de prueba se anota con @Test. [1]

JUnit es un framework Java para implementar test en Java. Se basa en anotaciones:

* @Test: indica que el método que la contiene es un test: expected y timeout.
* @Before: ejecuta el método que la contiene justo antes de cada test.
* @After: ejecuta el método que la contiene justo después de cada test.
* @BeforeClass: ejecuta el método (estático) que la contiene justo antes del primer test.
* @AfterClass: ejecuta el método (estático) que la contiene justo después del último test.
* @Ignore: evita la ejecución del tests. No es muy recomendable su uso porque puede ocultar test fallidos. Si dudamos si el test debe estar o no, quizás borrarlo es la mejor de las decisiones.

Las condiciones de aceptación del test se implementa con los asserts. Los más comunes son los siguientes:

* assertTrue/assertFalse (condición a testear): Comprueba que la condición es cierta o falsa.
* assertEquals/assertNotEquals (valor esperado, valor obtenido). Es importante el orden de los valores esperado y obtenido.
* assertNull/assertNotNull (object): Comprueba que el objeto obtenido es nulo o no.
* assertSame/assertNotSame(object1, object2): Comprueba si dos objetos son iguales o no.
* fail(): Fuerza que el test termine con fallo. Se puede indicar un mensaje.
Además existen otras posibilidades más avanzadas:

* Suites: es una colección de un conjunto de test que se ejecutan de forma independiente (@RunWith(Suite.class),@SuiteClasses({})
* Runners: Definen cómo ejecutar los test (@RuntWith)
* Test parametrizados: test genéricos que se ejecutan con juegos de datos distintos (@Parameters)
* Rules: Pueden ejecutar código antes, después o dentro de los métodos (@Rule). [4]

**Ejemplo:**

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-PabloSaraguro/blob/master/Ejemplo1.jpg)

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-PabloSaraguro/blob/master/Ejemplo2.jpg)

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-PabloSaraguro/blob/master/Ejemplo3.jpg) ![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-PabloSaraguro/blob/master/Ejemplo4.jpg)

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-PabloSaraguro/blob/master/Ejemplo5.jpg)

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-PabloSaraguro/blob/master/Ejemplo6.jpg)

**Referencias**

[1] 	N. Almeida, «Testing con JUnit 4,» [En línea]. Available: https://www.nestoralmeida.com/programacion/2019/06/testing-con-junit-4/.

[2] 	Universidad de Alicante, «Casos de prueba: JUnit,» [En línea]. Available: http://www.jtech.ua.es/j2ee/publico/lja-2012-13/sesion04-apuntes.html.

[3] 	E. Garay, «Pruebas Unitarias,» [En línea]. Available: https://es.slideshare.net/emergar/pruebas-de-unidad-75296957.

[4] 	E. Alarcón, «Guía rápida y definitiva para iniciarse con testing unitario,» [En línea]. Available: https://blog.softtek.com/es/testing-unitario.


