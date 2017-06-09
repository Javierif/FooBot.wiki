# Especificaciones de tablas de la BD
En esta sección pondré las especificación y significado de cada campo/tabla.

***

## TBFrase:
Tabla que almacena todas las frases de respuesta de la IA, se diferencia por el tipo.

### Tipos
<table>
  <tr>
    <th>ID</th>
    <th>SIGNIFICADO</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Saludo</td>
  </tr>
  <tr>
    <td>2</td>
    <td>No entiende</td>
  </tr>
</table>

### Especificaciones

<table>
  <tr>
    <th>CAMPO</th>
    <th>VALOR</th>
  </tr>
  <tr>
    <td>ID</td>
    <td>INT (IDENTITY 1,1) NO NULL</td>
  </tr>
  <tr>
    <td>FRASE</td>
    <td>VARCHAR (MAX) NO NULL</td>
  </tr>
  <tr>
    <td>TIPO</td>
    <td>INT NO NULL</td>
  </tr>
</table>

***



