
***
# WIKI E.G.O.

***

             (E.G.O ------> Empires Global Offencive)
### Descripción rápida del juego
--------------------------------------------------------------------------------------------------------------------
* EGO es un RPG (role-playing game) de un solo jugador, basado en conquistar todo El Continente, la tierra donde empieza la aventura del imperio fundado por el jugador. En el momento de crear tu imperio, el usuario se podrá asentar en diversas zonas, lo que condicionará su futuro económico, político y social. Existen varios imperios cercanos al del protagonista, y todas las decisiones que el emperador tome deben estar dirigidas a absorber o superar estos imperios.  
--------------------------------------------------------------------------------------------------------------------

# Percepción del usuario
* Al abrir el programa, se ejecuta un menú que ofrece varias opciones: `empezar` a jugar, `salir` del juego , ver `créditos` o `pausar` el juego:

**_[EMPEZAR]_**

![Menu EMPEZAR](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/Menu%20EMPEZAR.PNG)

**_[PAUSA]_**
![Menu PAUSA](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/Menu%20PAUSA.PNG)
**_[CREDITOS]_**

![Menu CREDITOS](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/Menu%20CREDITOS.PNG)
**_[SALIR]_**

![Menu SALIR](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/Menu%20SALIR.PNG)

* Tras esto, si el jugador desease continuar, se le preguntará si tienes alguna partida guardada. 
Si la respuesta es un sí, entonces te dará la opción de cargar la partida, tendrás varios
perfiles (5 concretamente, numerados del 0 al 4) donde guardar tus datos. Estos se guardan en un fichero externo al programa, lo que permite que se pueda seguir jugando desde la misma zona, aún habiendo cerrado el programa. 

**_[EJEMPLO]_**
![Cargamos una partida ya iniciada](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/CargaPartida.PNG)
-(El usuario afirma ser el jugador número 0, asique leemos el archivo correspondiente, y cargamos los datos necesarios para seguir la partida por donde la dejó la última vez).

* En el caso de que no tenga un perfil asignado, te hará escoger uno de los 5 perfiles, para que podamos guardar los datos en el, y empezar a jugar. Es necesario destacar que al asignar un perfil a un jugador nuevo, este se vacía, perdiendo los datos de su anterior usuario.
 
![CrearPartida](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/CrearPartida.PNG)
-(El usuario afirma no tener un perfil asignado, así que se le asigna uno, y la variable _partepartida_, a la que le corresponde ejecutar solo las partes que no se han jugado todavía, se iguala a 0 y se comienza desde el principio.)

* Toda la información que el usuario aporte, al igual que los avances del imperio y el valor de las variables, se irán guardando en un fichero por si deseas abandonar la partida y cargarla más tarde. El fichero tiene una forma determinada que es necesario mantener para que el programa funcione correctamente, sobre todo el número inicial de cada fila; que corresponde con el número del perfil al que se le asignan esos valores. Por ello el usuario no debería abrir el archivo con el fin de comprobar sus avances. 
* Para ello mismo se creó otro fichero llamado _decisiones.txt_, en el que hace un resumen de como ha ido la última partida que se ha jugado.

**_[historial.txt]_**

![historial.txt](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/historial.foto2.PNG)

-(Como ya se ha mencionado más arriba, el primer número corresponde al número del perfil, y es el único número que se mantiene constante independientemente de las partidas que pasen. El resto de números corresponden a información personal de cada partida, como el nombre del emperador, el nombre del imperio, el valor de las variables cuando se cerró el programa, o algunas variables concretas que son necesarias para conservar información aunque el programa se cierre; como la variable _unidos_ , que es una variable entera cuyo valor representa si el imperio protagonista tiene algún tipo de alianza con otros imperios)

* La primera decisión que debe tomar el usuario, es la de decidir su nombre y el de su imperio. Entre que decide uno u otro, se le preguntará si necesita un repaso de como funciona el juego. 

**_[EJEMPLO]_**
![nombres y explicación](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/Nombres%20y%20explicaci%C3%B3n.png)

* A continuación te pedirá dónde deseas asentarte. En función de la localización tendrás un crecimiento u otro. 

**_[EJEMPLO]_**
![asentamiento](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/asentamiento.PNG)

* La primera acción que realizará el jugador como emperador será mandar a algunos de sus súbditos en busca de recursos, en función de cuantos mande,  obtendrá recursos en diferentes cantidades; aunque cabe destacar que si mandase un número inadecuado de personas, podría perder parte de sus recursos, o incluso la partida entera.

**_[EJEMPLO 1]_**

![EXP1](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/Exp1.PNG)

**_[EJEMPLO 2]_**

![EXP2](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/exp2.PNG)
 
* Tras esto, el jugador se ve obligado a empezar a tomar decisiones más complicadas.
Si te asentaste en la costa, tendrás suficientes recursos (o debería tenerlos) para crear un barco y mandar a una tripulación en busca de más recursos. Si decides crear el barco, este partirá, y en función de una variable aleatoria, obtendrás beneficios como recursos, madera metal o alimentos, o incluso una alianza con otro imperio vecino; aunque también puede salir mal y que el barco no regrese nunca, perdiendo a toda la tripulación y el dinero y recursos invertidos. 
* Si por lo contrario elegiste asentarte en la meseta o en la cordillera, se te planteará otra situación. En ella, unos individuos sin identificar, se acercan a la muralla que rodea tu joven imperio, con intenciones desconocidas. Resultan ser diplomáticos del imperio alfa.
[Sección del esquema que correspondería a esta parte del juego]

`[Representación esquemática de las alianzas al llegar a las guerras]`

`[COSTA] `

![](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/1111.png)

`[MESETA Y CORDILLERA]`

![](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/2222.png)

En función de si han forjado la alianza o no tendrán más posibilidades de ganar las siguientes guerras en base a otra variable aleatoria. Antes de comenzar la guerra, de nuevo se le ofrecerá al jugador ir en busca de recursos o en caso contrario no enviar a nadie. Esto será importante, debido a que en función de la población que este posea, además de otros recursos, el jugador puede quedarse sin algún recurso y perder directamente la partida. La primera batalla será contra el imperio Beta, en función a una variable aleatoria pueden suceder varias cosas, rendición del enemigo, victoria aplastante, victoria con pérdidas en el ejercito o la destrucción total de las tropas aliadas. Si el jugador gana esta batalla, tendrá la posibilidad de conquistar el territorio del imperio derrotado, pero esto le puede llevar también a ser emboscado por la alianza del ejercito Delta y el Omega, los cuales se alían contra el jugador dando así comienzo a la batalla final. Nuevamente, en base a una variable aleatoria se decidirá el destino del jugador, pudiendo ganar, perder o incluso habiendo ganado, sufrir un amotinamiento por parte de sus generales debido a la pérdida de tropas.

**_[Esquema explicativo de como se pueden desarrollar las guerras durante la etapa final del juego]_**

![guerras](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/guerras.png)

-(Este modelo de progreso, no se eligió al azar. Tiene una serie de ventajas que permiten al usuario tener una experiencia de juego plena, sin que los programadores tengan que separar en exceso las ramas de la historia, ya que eso conllevaría un aumento significativo en las líneas de código).

* Otra cosa que se consigue con este modelo, es dar la sensación de poder decidir al usuario, y de que la realidad virtual de EL Continente tiene vida propia. Al usuario se le plantea que tiene a 4 imperios cercanos con los que podrá hacer la paz o la guerra. Sin embargo, a la hora de la verdad, las decisiones están algo limitadas, lo que facilita muchísimo la redacción del código. Por ejemplo: La primera batalla, esta redactada de una manera bastante compacta, puesto que se haya aliado o no el usuario con el imperio Alfa, la guerra la tendrá contra el imperio Beta; simplemente, diremos que este último absorbió al primero, en caso de que no exista la alianza. Y en la segunda guerra; siempre se plantea como una batalla masiva contra un enorme imperio creado por la alianza familiar entre los imperio Delta y Gamma. Una gran batalla final para que el usuario se quede con un buen sabor de boca al terminar el juego, tanto si gana como si pierde. 
* En definitiva, el juego se desarrolla buscando siempre el punto de equilibrio entre ofrecer una buena experiencia al jugador, y no cargar a los programadores con un excesivo trabajo, que aunque no se complicado, puede llegar a ser muy desesperante puesto que encontrar un error en un programa con 800 líneas de código, no se puede comparar con el buscarlo en 2000 líneas; aunque el error sea el más sencillo.

***
# Estilo de Programación
* En cuanto al estilo con el que se ha decidido programar el código, se puede decir que ante todo se ha intentado mantener el orden en un programa que ciertamente es bastante lioso por la cantidad de ramas que se abren  al jugar. Y como somos conscientes de ello, decidimos que el código se organizaría de esta manera: 
## FUNCIONES
Están separadas en las que narran la historia (episodios) y en las funciones necesarias para que tanto estos como el resto del programa funcionen. Todas están definidas entre el _struct _y el _main_, y redactadas en la parte final del código. Prácticamente la única funcionalidad que no está fuera del _main_, en forma de función, es el menú inicial; que aunque a priori pueda parecer realmente largo y complejo, en realidad tiene ese aspecto por la funcionalidad de guardar partida y continuarla, que conceptualmente no es excesivamente compleja, pero la ejecución se complica un poco. Existen unas excepciones en los episodios, que son el caso de los número 2 y 4, que son los más sencillos yo requieren de una función específica. 

**_[Esquema explicativo de como está estructurado el código del juego (programa.c)]_**

![](https://github.com/aigora/twIQ_2021-anuelometro/blob/master/FOTOS/esquema%20funciones2.png)

## FORMATO DE IMPRESIÓN 
* Somos conscientes de que es mucho texto el que hay que leer cuando se juega a EGO, y por eso hemos tratado de implementar un lenguaje común tanto para el código, como para lo que se imprime por pantalla. 
* Lo más importante son las tabulaciones (tanto en partida como el código). Para que el usuario pueda encontrar; de un vistazo, donde estaba leyendo antes de que se actualizase el texto, puesto que en determinadas ocasiones, pueden aparecer varios párrafos de mediano o gran tamaño, y es fácil que los novatos se pierdan las primeras partidas.
* Durante el desarrollo nos planteamos también la opción de programar el juego para que se fuse actualizando la pantalla de vez en cuando (eliminándose así el texto impreso anteriormente, y que ya ha sido leído por el usuario), y así se facilitaría la lectura. Sin embargo, esta opción se descarto, puesto que preferimos que quedasen todas las decisiones a mano, y que si se querían consultar, solo hiciera falta deslizar la pantalla hacia arriba. 
