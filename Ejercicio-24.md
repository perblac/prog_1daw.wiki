<html>
  <head>
  </head>
  <body>
    <p>
      <ins><b>Ejercicio 24 </b></ins>: Programa en el mismo paquete <b>daw.zoo</b> la clase ContenedorAnimales, que representa a cualquier cosa que pueda guardar un conjunto de animales.
    </p>
    <img src="https://github.com/perblac/prog_1daw_t5/blob/main/E24t5/img.jpg" width="1038 px" style="max-width:100%;">
    <ul>
        <li>
            La propiedad “animales” es un conjunto con los animales que hay en el contenedor.
        </li>
        <li>
            añadir: Añade un animal al contenedor, solo si hay una plaza disponible para él. Esto nos lo devuelve el método auxiliar “comprobarDisponibilidadPlaza”. En caso de añadirlo, devuelve true y si no, devuelve false. En caso de añadir el animal, este deberá ser marcado como enjaulado.
        </li>
        <li>
            retirar: Retira el animal del contenedor. Si el animal pasado como parámetro no está en el contenedor, devuelve false. En otro caso, devuelve true.
        </li>
        <li>
            getPesoActual: Devuelve el peso de todos los animales que hay en el contenedor.
        </li>
        <li>
            getNumeroAnimales: Devuelve el número de animales que hay en el contenedor.
        </li>
        <li>
            comprobarDisponibilidadPlaza: Se implementará en las clases hijas para saber si el animal recibido como parámetro puede ser añadido o no, al contenedor.
        </li>
    </ul>
  </body>
<footer>
    <hr>
    <p align="right">
        <a href="https://github.com/perblac/prog_1daw_t5/wiki/Ejercicio-25">Ejercicio 25</a>
    </p>
    <p align="left">
        <a href="https://github.com/perblac/prog_1daw_t5/wiki/Ejercicio-23">Ejercicio 23</a>
    </p>
</footer>

</html>