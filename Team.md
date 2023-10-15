<style>
  table {
    width: 100%; /* Ancho de la tabla al 100% del contenedor */
    border-collapse: collapse; /* Colapso de bordes para una apariencia más limpia */
  }

  th {
    background-color: #333; /* Color de fondo para los encabezados */
    color: white; /* Color de texto en los encabezados */
    font-weight: bold; /* Texto en negrita en los encabezados */
    padding: 10px; /* Relleno para espacio alrededor del contenido */
  }

  th, td {
    border: 1px solid #ddd; /* Borde en todas las celdas */
    text-align: center; /* Alineación central del texto */
  }

  td {
    padding: 10px; /* Relleno para espacio alrededor del contenido */
  }
</style>


En este ejemplo, hemos definido un estilo CSS en un bloque <style> que se aplica a la tabla y los encabezados. Los estilos incluyen un fondo oscuro para los encabezados (background-color), texto en blanco (color), texto en negrita (font-weight), y espacio alrededor del contenido (padding). También hemos definido un borde (border) para todas las celdas de la tabla.

Puedes personalizar los estilos CSS según tus necesidades, cambiando los valores de las propiedades CSS para adaptar el aspecto de los encabezados de la tabla a tu diseño específico.






<table>
  <tr>
    <th>Rol</th>
    <th>Asignado</th>
    <th>Función</th>
    <th>Tiempo invertido en el rol(hrs)</th>
  </tr>
  <tr>
    <td>Líder del proyecto</td>
    <td>Juan Coronel</td>
    <td>El líder del proyecto se encargó se crear y asignar las tareas correspondientes a la ejecución del proyecto.</td>
    <td>4</td>
  </tr>
  <tr>
    <td>Líder del negocio</td>
    <td>Julián Villate</td>
    <td>El líder del negocio se encargó de analizar cuales eran las necesidades del negocio y que podíamos aportar a el.</td>
    <td>3</td>
  </tr>
  <tr>
    <td>Líder de datos</td>
    <td>Andrés Párraga</td>
    <td>El líder de datos se encargó de entender y analizar los datos para convertirlos a un estado en que se pudieran trabajar.</td>
    <td>3</td>
  </tr>
  <tr>
    <td>Líder de analítica</td>
    <td>Julián Villate</td>
    <td>El líder de analítica se encargó de mantener la coherencia del proyecto según los objetivos planteados en un inicio.</td>
    <td>1</td>
  </tr>
</table>
