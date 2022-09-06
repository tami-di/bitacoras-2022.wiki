# Semana 3

Esta semana tuvimos que crear un nodo que se subscriba al tópico donde publica el joystick, y luego publicar en el tópico de las ruedas, mapeando así, el movimiento de las ruedas lineal y angularmente. Sumado a esto, que el boton B actúe de freno. 

Este desafío en particular, sentí que pude entender mucho mejor el proceso de como este se realizaba gracias a la explicación paso a paso de la clase, donde se especifico que hacia y como funcionaba cada comando. 
Esto fue de gran utilidad ya que, para mi lo mas complejo era entender que hacia cada comando al crear un nodo, ahora pude entender cual es la relación entre un subscriber y un publisher.

Luego, con el movimiento lineal y angular ya mapeado, pudimos hacer el test de manejo del Duckiebot. 
Al testearlo nos dimos cuenta de que giraba con mucha facilidad por lo que era difícil de controlar.
Para arreglar esto agregamos una 'zona muerta' que acortaba el rango en el que se movía angularmente el bot, esto logro que sea mucho más fácil de controlar con el joystick. 