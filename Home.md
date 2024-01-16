# Bitacora del proyecto de mecatrónica
## Un poco sobre mí
Estudiante avanzado en Ingeniería Robótica Software, en la fase final de mis estudios. Poseo una destacada habilidad para la creatividad y enfoque problemático, proponiendo soluciones innovadoras. Mi especialización se centra en el desarrollo de software y poseo un dominio sólido en matemáticas. Mi objetivo es contribuir con proyectos que promuevan un mundo más confortable, sostenible y enriquecido. 

## Primer boceto
Ya tenemos la idea inicial del robot. Mi intención es crear un robot movil que se acerque a las basuras (papeleras de las pequeñas, no contenedores) y las recoja. Sin embargo, es una tarea grande y de momento nos centraremos en la mecanica de recoger la basura una vez el robot está en la papelera. Si el proyecto sale adelante, mi intención es continuarlo como TFG y allí ampliar el moverse por un entorno y dirigirse hacia las papeleras. La idea inicial del proceso de recoger la basura se explica bien en este dibujo:

![](https://github.com/mwiesenberg2020/Mecatronica-2023-2024/blob/main/Wiki-media/Boceto_1.jpg)

## Ideando que articulaciones usar
El robot se moverá en un plano yz y abrirá y cerrará las pinzas. Para el movimiento en el plano me he inspirado en las impresoras 3D. Para el movimiento en z tenemos dos opciones. o utilizar correas o "espirales". he boceteado el siguiente diseño para la opción con espiral y creado un objeto en 3D con freeCAD necesario para unir la tuerca enganchada a la espiral con las barras laterales.

![](https://github.com/mwiesenberg2020/Mecatronica-2023-2024/blob/main/Wiki-media/primer_idea_arr_abajo.png)

## Usando inkscape
En clase hemos aprendido a utilizar la herramienta de inkscape que será útil para realizar dibujos de bocetos, o directamente diseños. Para bocetear prefiero la tablet porque me es mas comoda ya que me recuerda a pintar a mano pero será muy útil en el futuro para diseñar los planos del proyecto final.

## Montando una impresora 3D
Para el proyecto venía muy bien una impresora 3D y como hacía mucho que quería una esto me ha impulsado a comprármela. Es el modelo neptune 4 pro  de ELEGOO. Hoy he estado montandola y al montarla me he fijado en los mecanismos que utiliza para moverse y me han inspirado mucho asi que he decidido cambiar mi idea anterior para el movimiento de arriba a abajo de forma que en vez de haber un tornillo en el medio habrá dos en los laterales. Voy a crear una pieza de prueba que solo implemente el movimiento de arriba a abajo para probar como va. Para los motores también he pensado utilizar los que tengo de lego mindstorms ev3. 

## Primer prototipo de movimiento arriba-abajo 
Creé un prototipo que tenía dos roscas a los lados (como la impresora) y otro que tenía una en el medio. Al final nos decantamos por la segunda opción al hablarlo con mi compañero. En principio queria hacer el sistema con tuercas M-10 pero en la ferretería solo tenian M-8 asi que cambié el modelo para tuercas M-8. 

![modelo para tuerca M-10](https://github.com/mwiesenberg2020/Mecatronica-2023-2024/blob/main/Wiki-media/arrabajo_movM-10.png)

> modelo para tuerca M-10

![modelo para tuerca M-8](https://github.com/mwiesenberg2020/Mecatronica-2023-2024/blob/main/Wiki-media/arrabajo_movM-8.png)

> modelo para tuerca M-8

Esta pieza es movil. Se engancha a una tuerca M-8 la cual estaenroscada en una rosca central, esta rosca central es movida por el motor. El motor que es de lego mindstorms se junta a la rosca a través de una pieza que une una pieza de lego en forma de cruz (enganchada al robot) y una tuerca(sujeta a la rosca). 

![union motor rosca](https://github.com/mwiesenberg2020/Mecatronica-2023-2024/blob/main/Wiki-media/union_motor_tuerca.png)

> union entre motor y rosca

Por otro lado la pieza movil se desliza por unas barras de 10mm de diametro que se encuentran en los laterales y que están fijas a unas piezas fijas que se ponen arriba y abajo.

![pieza fija](https://github.com/mwiesenberg2020/Mecatronica-2023-2024/blob/main/Wiki-media/arrabajo_fijoM-8.png)

> pieza fija

Esta pieza fija tiene un agujero en el centro para dejar pasar la rosca que actualmente no esta cortada para poder decidir posteriormente su dimensión. 
En la ferretería no tenían barras asi que use unas perchas para probar el modelo, que al ser de madera no deslizan mucho pero se puede comprobar si funciona el prototipo (suerte que eran de 10mm d).

![perchas ](https://github.com/mwiesenberg2020/Mecatronica-2023-2024/blob/main/Wiki-media/perchas.jpeg)
 
> Perchas utilizadas para hacer las barras

![prototipo para movimiento arriba abajo](https://github.com/mwiesenberg2020/Mecatronica-2023-2024/blob/main/Wiki-media/arrabajo_prototipo.jpeg)

> Prototipo para movimiento arriba abajo

[Video demostracion del prototipo](https://github.com/mwiesenberg2020/Mecatronica-2023-2024/blob/main/Wiki-media/arrabajo_video.mp4)

Para que deslize bien la tuerca he puesto grasa por la rosca. Para las barras quiero intentar encajar en los agujeros de la pieza movil una barra hueca de 10mm para que se deslice por una de 9mm. Si no estan las medidas que necesito modificare el modelo. 

## Prototipo de la garra
Para agarrar la tapa con la basura necesitaremos una garra con pinzas circulares que formen un circulo del mismo radio que la basura y con un circulo arriba para sujetar la basura entre la pinza en la garra. Para empezar he cogido un ejemplo de garra anterior de esta pagina [Garra Freecad](http://www.iearobotics.com/wiki/index.php?title=Freecad:_Pinza_mecanica). A esta garra le he modificado el tamaño, para que sea mas grande y pueda coger la basura, los orificios ya que en vez de juntar las piezas con tornillos lo hago con piezas de lego mindstorms para unirlas y por último las pinzas que deben formar un circulo del diámetro de la basura ( un pelín mas para margen de error y rozamiento). Todos estos cambios los he hecho con freecad pero como no tengo un gran control de él, hay algunas cosas que sospecho que con un sistema de etiquetas( usar referencias a un objeto en vez de copiar y pegar) hubiera quedado mas limpio el archivo freecad pero como en este punto ya estaba a contrarreloj decidí hacerlo como sabía. para juntar el motor de lego a la garra también edité la base de la garra. Lo mas difícil fue encajar el motor a la base porque tenía que poner los agujeros para las piezas de unión lego en la posición y distancia exacta y eso requirió tomar muchas medidas exactas. 

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/WhatsApp%20Image%202023-12-20%20at%2010.32.11(1).jpeg)

> Prototipo de la garra

## Prototipo final del movimiento arriba y abajo. 
Para mover el robot de arriba a abajo habíamos hecho primero un prototipo de prueba. Ahora tenemos que tener en cuenta que en la superficie móvil debe ir el movimiento de izquierda a derecha y la garra, así que hay que hacerla mas grande y con agujeros en las posiciones correctas para que se puedan enganchar las piezas. El prototipo anterior lo hicimos con palos para probar. Para este nuevo compramos unas varas de metal para que sea mas deslizante. la idea realmente era que la pieza móvil por donde pasa la barra también fuera de metal (introduciendo un cilindro de metal por ejemplo) para poder crear la menor fricción posible añadiendo grasa. Pero no encontramos nada para comprar con el que pudiéramos cumplir que el cilindro interior del que ponemos en la plataforma móvil sea igual al del exterior de la barra, ya que o bien no eran precisos los radios de las cosas que compramos o no había del tamaño que buscábamos sin gastarnos mucho dinero. Al final solo la barra era de metal y es la propia plataforma la que se desliza por ella. Compramos una barra de cobre y la cortamos en cuatro trozos con una sierra para metal. 

En este nuevo prototipo tenemos cuatro barras formando un cuadrado por las que se desliza la plataforma que tiene pasando por su centro la rosca. En la plataforma de arriba le añadimos gomas (realmente de pelo) para crear fricción y que se quedara fija. En la parte de abajo, que imprimimos mal, con el radio de los huecos para las barras mayores de lo que debían, los rellenamos con silicona para rellenar el hueco y fijar la barra. Es la pieza mas grande y por lo tanto la mas larga de imprimir. 

La parte de abajo debe guardar el motor del movimiento de arriba abajo así que medimos el motor (que es bastante grande), creamos el hueco y añadimos unas piezas con agujeros para unir con lego el motor a la plataforma de abajo. Lo mas difícil realmente es calcular las medidas exactas ya que el motor no es una pieza simple cuadrada y la impresora no es tampoco perfecta. Al final a la pieza hubo que lijarle una pared un poco para que encajara el motor.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/WhatsApp%20Image%202023-12-20%20at%2010.32.12.jpeg)

## Conclusión

La parte mas difícil fue crear las piezas en freecad procurando que todas las medidas estén donde deben y todo encaje pero estamos orgullosos de haber sido capaces de crear algo que funcione, que todo encaje y haber aprendido a crear piezas "complejas" en freecad con la entornos de trabajo de sketcher y part. También nos hemos dado cuenta de lo difícil que es encontrar las piezas que necesitas para un proyecto y que es mas fácil comprar lo que encuentres y luego ajustar el diseño a lo que tienes que encontrar lo que se ajuste al diseño inicial. Tener una impresora 3D es de una utilidad inimaginable. Por otro lado ha sido nuestro primer contacto con la mecánica y aunque para muchos este proyecto será una "chapuza" nos ha aportado muchos conocimientos ya que hemos decidido hacerlo desde cero y eso era lo más importante para nosotros. 

Personalmente la idea me parece muy buena pero con esto me he dado cuenta que con mis conocimientos no es suficiente para crear el robot y necesitaría ayuda de alguien de este campo para crearlo, pero espero que este proyecto sirva de ayuda para plasmar la idea que tengo y quien sabe si en un futuro hacerla posible, eso sí, yo me encargo de la programación mejor (y de dirigir el proyecto ya que es mi idea :p). 
