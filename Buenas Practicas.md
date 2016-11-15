# Manual de Buenas prácticas

En esta página se resumen una serie de consideraciones que se deben
adoptar cuando se trabaja colaborativamente en equipo:

- Añadir documentación en el código sobre cómo se pueden utilizar las
diferentes funcionalidades y qué es lo que hace cada una.

- Ser consistente con el uso de los tabuladores o espacios. La política
a emplear debe ser establecida por los colaboradores de cada repositorio
ya que hay varias estrategias que se pueden utilizar.

- Crear **Issues** para plantear dudas, registrar un bug que se haya 
encontrado, proponer o mejorar una característica.

- En los repositorios donde tengamos permisos para escribir siempre 
crear ramas personales de desarrollo para cada tarea y una vez concluida,
realizar un **Pull-Request** para integrarlo en la rama principal. La convención
para nombrar a las ramas de desarrollo es `<nombre_usuario>-<fecha_formato_ingles>-<decripcion_corta>`.
Si alguna de las tres partes del nombre de la rama tiene más de una palabra usar
el *guión bajo* simulando un espacio.
En caso de solo tener acceso de lectura, utilizar un **Fork** y repetir la estrategia
del **Pull-Request** pero con nuestra copia del repositorio.

- Cada commit que se haga en el repositorio debe estar correctamente
identificado y con un mensaje explicativo de qué hace y por qué lo hace.
Además, es muy conveniente separar commits por funcionalidades ya que
ayuda a la trazabilidad y a la depuración en caso de que aparezcan
errores. El mensaje del commit se suele dividir en dos partes, la primera
línea a modo de resumen y separado de una línea en blanco, un párrafo más
extenso donde se realiza una explicación más detallada.
También es interesante firmar los commits (opción -s de `git commit`)

- Utilizar, al menos, los ficheros README.md, LICENSE y CONTRIBUTORS.
El primero se encarga de dar información básica acerca del repositorio,
el segundo contiene la licencia y el último lista los contribuidores
del mismo.

- Utilizar el fichero .gitignore para evitar subir archivos generados
o temporales.

- Si váis a realizar operaciones *delicadas* como **merge** o **rebase**
se recomienda crear una rama temporal que evite la posible pérdida de 
commits.
