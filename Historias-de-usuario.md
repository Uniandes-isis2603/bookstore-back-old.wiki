## Historias de usuario:

| ID | Nombre | Resumen |
| ------------- | ------------- | ------------- |
| [HU01](#hu01)| Consultar catálogo de libros e información detallada de un libro | Como usuario quiero navegar el catálogo de libros y ver el detalle de un libro para observar los que más me interesan y ampliar la información de ellos |
| [HU02](#hu02)| Consultar la lista de autores e información detallada de un autor| Como usuario quiero navegar la lista de autores y ver el detalle de un autor para observar los autores de mi interés y ampliar información acerca de ellos |

### <a id="hu01"></a>Detalle HU01 Consultar catálogo de libros e información detallada de un libro

| Elemento | Descripción |
| ------------- | ------------- |
| Consultar catálogo de libros e información detallada de un libro  | Como usuario quiero navegar el catálogo de libros y ver el detalle de un libro para observar los que más me interesan y ampliar la información de ellos |
| Criterios de aceptación | |
| | Al ingresar a la aplicación web el usuario debe encontrar la sección de libros abierta donde se muestra un listado de todos los libros. Cada ítem (tarjeta) deberá mostrar la portada del libro, su nombre, el nombre del autor y su fecha de publicación. |
| | En la parte inferior debe existir un contador con la cantidad de libros que se están mostrando en el momento. |
| | Al momento de que el usuario haga clic en un libro se le llevará a otra página donde podrá ver el detalle del libro. Ahí podrá observar su nombre, imagen (portada), su isbn, descripción, fecha de publicación, el nombre de la editorial, el nombre del (los) autor(es) y adicionalmente existirá una sección donde se podrán observar las reseñas que se le han hecho al libro. Estas reseñas deberán contar con el nombre de quien hizo la reseña, el texto (opinión) y la fuente. |
| | El detalle del libro deberá tener la funcionalidad de poder devolverse a la página donde se encuentra el catálogo completo de libros. |
| | La interfaz gráfica de la página debe adaptarse al tamaño de la pantalla del dispositivo. |
| Mockup catálogo de libros | ![Consultar catálogo de libros (1)](https://user-images.githubusercontent.com/51431125/150852826-36eb6421-27c9-48e6-9314-c33da36e0b7d.png) |
| Mockup detalle de un libro | ![Consultar catálogo de libros (2)](https://user-images.githubusercontent.com/51431125/151027169-827c7944-5ce0-4107-b8cc-dbf7e6725570.png) |

|Criterio| Revisión|
|---|---|
| `Independiente`| La HU es independiente se centra en el catálogo de libros y sus detalles, no se necesita tener implementada otra HU. | 
|`Negociable`| En la HU se puede negociar el detalle de un libro. Qué tanto detalle es importante tener para cada libro, ¿se puede pensar en reducir algunos atributos como el ISBN?  |
| `Valiosa`| La HU es la más importante de la aplicación dado que el objetivo es enseñar a los usuarios los libros de la librería *B O O K L Y*. |
| `Estimable`:| La HU puede que sea la que tome más tiempo ya que es la más importante, sin embargo, puede ser desarrollada en el marco de una semana. |
| `Pequeña`| La HU está acotada para que sea desarrollada a su totalidad sin afectar a las demás HUs que pueden tomar menos tiempo en desarrollarse. |
| "`Testeable`"| La HU se puede probar fácilmente a partir de datos de libros y comprobar su respectivo despliegue. |

### <a id="hu02"></a>Detalle HU02 Consultar la lista de autores e información detallada de un autor

| Elemento | Descripción |
| ------------- | ------------- |
| Consultar catálogo de autores e información detallada de un autor | Como usuario quiero navegar la lista de autores y ver el detalle de un autor para observar los que más me interesan y ampliar la información acerca de ellos |
| Criterios de aceptación | |
| | Cuando el usuario haga clic en la sección de *autores* deberá mostrarse la lista de autores a modo de "tarjetas" en donde se podrá visualizar el nombre del autor y fecha de nacimiento. Adicionalmente, deberá tener una imagen alusiva a una persona (puede ser genérica). |
| | En la parte inferior debe existir un contador con la cantidad de autores que se están mostrando en el momento. |
| | Al momento de que el usuario haga clic en un autor se le llevará a otra página donde podrá ver el detalle del autor. Ahí podrá observar su nombre, su imagen (genérica), su fecha de nacimiento, los premios que el autor ha recibido y las organizaciones que le han otorgado los premios. En la lista de premios cada uno deberá mostrar el nombre alusivo al premio, su descripción, la fecha  en la cual se le entregó al autor, el nombre de la organización que le entregó el premio y el tipo de organización (pública, privada o fundación). |
| | El detalle del autor deberá tener la funcionalidad de poder devolverse a la página donde se encuentra la lista completa de autores. |
| | La interfaz gráfica de la página debe adaptarse al tamaño de la pantalla del dispositivo. |
| Mockup lista de autores | ![Consultar catálogo de libros (3)](https://user-images.githubusercontent.com/51431125/151075213-518f149c-6295-48f4-9ce5-1ac82e2c00ca.png) |
| Mockup detalle de un autor | ![Consultar catálogo de libros (4)](https://user-images.githubusercontent.com/51431125/151207725-508b3280-006d-4acd-aa02-f497d3bdd442.png) |