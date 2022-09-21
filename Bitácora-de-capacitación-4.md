# Semana 4 

En esta capacitación se tenia como desafío implementar un sistema de segmentación por color, es decir, poder identificar a los patos de Duckietown por su color. Para esto se busca el contorno de los blobs, se genera una mascara y luego eso se enmarca en un rectángulo, identificando al pato. 

Al enfrentar el desafío, tuvimos unos problemas técnicos con el computador al principio y luego con algunos comandos de ROS que nos estaban tirando un error, lo que genero grandes dificultades para realizar el desafío en si. Una vez que ya estaba funcionando todo correctamente pudimos avanzar con el código para generar el marco de los patos, pero no pudimos terminar a tiempo. 

En particular, los conceptos vistos en clases ayudan a entender que vamos a hacer de manera practica, como las diferencias entre las gamas de colores HSV y RGB, al igual que los conceptos de erode y dilate que ayudan a identificar de mejor forma el blob. 
Sin embargo, la mayor parte del código no se entiende muy bien en lo teórico, ya que, es difícil entender que se quiere hacer sin verlo, por lo que a la hora de hacer la parte practica es difícil avanzar sin ayuda de un auxiliar. 

Para un futuro quizás se podría mostrar parte del código y que hace cada elemento, o quizás realizarlo en conjunto, para así optimizar un poco el tiempo y poder lograr los desafíos en la misma clase. 
