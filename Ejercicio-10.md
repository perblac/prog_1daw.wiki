<html>
  <head>
  </head>
  <body>
    <p>
      <ins><b>Ejercicio 10 </b></ins>: Programa todas las clases del diagrama de clases Adivinanzas.
    </p>
    <img src="https://github.com/perblac/prog_1daw_t5/blob/main/E10t5/img.jpg" width="100%">
    <ul>
        <li>
            Adivinanza: Es una clase que representa una adivinanza que tiene que acertar el usuario. Posee un enunciado, un String con su respuesta correcta y también guarda el instante en que se llama al método “getEnunciado”. Este instante, al principio es null.
        </li>
        <ul>
            <li>
                Constructor: Crea una adivinanza con un enunciado y su respuesta correcta
            </li>
            <li>
                getEnunciado: Asigna la propiedad “inicio” con el instante actual y después devuelve el enunciado de la adivinanza
            </li>
            <li>
                comprobar: Comprueba si el String pasado como parámetro coincide con la respuesta correcta de la adivinanza. Se mirará el instante actual, y se comparará con el instante guardado en “inicio”. Si han pasado más de 30 segundos se lanzará una TiempoSuperadoException. En caso contrario, si la respuesta es correcta el método terminará sin hacer nada más, pero si es incorrecta se lanzará una AdivinanzaIncorrectaException.
            </li>
        </ul>
        <li>
            AdivinanzaExcepcion: Clase que representa una excepción con una adivinanza
        </li>
        <li>
            AdivinanzaIncorrectaException: Exception que se lanza si se falla una adivinanza
        </li>
        <li>
            TiempoSuperadoException: Excepción que se lanza si se superan 30 segundos
        </li>
    </ul>
  </body>
<footer>
    <hr>
    <p align="right">
        <a href="https://github.com/perblac/prog_1daw_t5/wiki/Ejercicio-11">Ejercicio 11</a>
    </p>
    <p align="left">
        <a href="https://github.com/perblac/prog_1daw_t5/wiki/Ejercicio-9">Ejercicio 9</a>
    </p>
</footer>

</html>