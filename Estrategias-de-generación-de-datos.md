# Pool de datos a-priori
Para esta estrategia utilizamos cypress con cucumber+gherkin y generamos unos casos de prueba los cuales reciben tablas especificadas en los archivos .feature que se tienen para los tests.

Se evidenciaron incidencias que podríamos considerar como defectos:
1. En tags se puede crear un tag cuyo nombre sea solo números, esto es bastante sospechoso ya que el contenido de un blog se busca ordenar en formato Human Readable.
2. En tags se puede crear un tag con un color cuya cadena de caracteres sea de longitud 5, un hexadecimal ha de tener 6 caracteres.
3. Cuando se crea un tag navegando por internal tags, nos devuelve a internal tags pero el tag se crea como uno normal.
4. Cuando se llena el campo de descripción con mas caracteres de los requeridos (500) y se deja el título vacío, nos muestra un error solamente en el título vacio, y despues nos muestra un error en la descripcion. Cosa que no debería pasar de acuerdo a buenas prácticas del diseño web.
5. Es imposible testear correctamente las funcionalidades adicionales como google, X (antes conocida como twitter, un poco de Dross jajaja) y demás ya que no se encontró forma de hacer una correcta obtención de los botones de la interfaz con uso de cypress. Todos los elementos para expandir estas opciones tienen las mismas características (selectores y children) así como contenidos de texto.

## Se aplico el approach in-line para kraken

# Pool de datos (pseudo) aleatorios dinámico
Para la aplicación de esta estrategia de generación de datos se usó la librería https://github.com/faker-js/faker. El uso de esta estrategia se evidencia dentro de la carpeta 'cypress', donde se generan datos aleatorios para validar inicios de sesión fallidos, creación y edición de páginas y posts.

De la librería faker-js se usaron principalmente los módulos de 'string' y 'lorem' para la generación de títulos y contenido de las publicaciones.

Se evidenciaron incidencias que podríamos considerar como defectos:
1. Se puede crear página nueva con titulo vacío
2. Se puede editar una página existente removiendo el cuerpo de esta
3. Se puede editar una página y remover de ella el encabezado y aun asi se guarda
4. Page URL no informa al usuario que ha de ser llenada si esta está vacía
5. Todas las páginas pueden ser borradas solo con un pop up de confirmación
