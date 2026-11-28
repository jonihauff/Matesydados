# Matesydados

## Trello
[link a tablero público] (https://trello.com/b/FK8FIHJg/mateydados)

## Sprints:

### TP-0:
#### Objetivos
- Crear una propuesta de trabajo con un universo que se adapte a los requerimientos de la cursada.
- Crear primer repo con la documentacion inicial.
#### Historias de usuario
- Quiero que el usuario pueda buscar, filtrar y recibir recomendaciones de juegos de mesa
#### Criterio de aceptación
- Los objetos del universo elegido deben contar con atributos propieos que permitan ordenar, clasificar y filtrar.
- Los objetos deben relacionarse entre si y tener clasificaciones.
- Debe haber disponibles datos reales, tener volumen y calidad para adaptarse al TP sin que sea forzado.
- Deben tener una utilidad real y resolver un problema real.
#### Retrospectiva
La elección del universo fue rápida, ya es de interes de los miembros del equipo y eventualmente representa una solucion para estos y otros usuarios. Los datos fueron accesibles por medio de sitios con API y datasets ya armados.
Fue retador pero enriquecedor incorporar nuevas herramientas y sistemas de trabajo como los registros de avances del proyecto, trello y este mismo documento de gestion.
La mayor dificultad fue pasar de una idea a ordenar todo un proyecto por etapas, en equipo, en orden y la división de tareas.

### TP-1:
#### Objetivos
- Crear las clases necesarias.
- Crear una interfaz.
- Finalizar con una primera version funcional.
#### Historias de usuario
- Quiero que el usuario pueda interactuar con la terminal y solicitar una busqueda facilmente.
- Quiero que el usuario pueda buscar un juego ingresando el nombre completo o parte de el.
- Quiero que el usuario pueda filtrar los juegos por preferencia.
- Quiero que el usuario pueda ver el catalogo completo de juegos.

#### Criterio de aceptación
- El menú se ejecuta en un bucle continuo (while True) hasta que el usuario elija la opción de salir (4).
- Muestra un mensaje de error si se ingresa una opción inválida sin que el programa cierre inesperadamente.
- La búsqueda es case-insensitive.
- Si no hay coincidencias o el usuario no igresa nada, el sistema muestra un mensaje informativo sin interrumpir el bucle de la aplicación.
- El sistema obtiene las categorias disponibles y se las muestra al usuario.
- Retorna todos los juegos que incluyan la categoría consultada.
- La clase Catalogo almacena las instancias en una lista interna y notifica por consola la cantidad total de juegos cargados.
- Se imprime al usuario cada juego con sus detalles del catalogo completo disponible.

#### Retrospectiva
Que salió bien:
Creo que hubo una buena separacion en las responsabilidades del codigo, para que la terminal, catalogo, juego y main tuvieran tareas definidas.
Hubo una incorporacion de lambda por primera vez para simplificar funciones.
La primera versión de la aplicacion se encuentra funcionando y sin errores hasta el momento.
Se incorporaron nuevos datasets de 500 y 10.000 juegos adaptados al TP, fueron creados a partir de un dataset padre basado en datos de https://boardgamegeek.com/ con un scrip generador, ambos obtenidos con apoyo de una IA. fueron creados con la finalidad de probar el programa con volumenes mas grandes de datos.
El mayor desafio fueron las integraciones entre el catálogo y la terminal, los errores que generaron y encontrar cual es el error para poder solucionarlo. 

Que se puede mejorar:
Trabajar con ramas independientes para cada parte del proyecto (aunque sea yo el único autor) para aprender a trabajar en diferentes ramas como lo haría en un equipo en un trabajo real.
Hacer un commit por cada tarea resuelta.
Agregar mas comentarios al código que describan funcionalidades por segmentos.

### TP-3:
#### Objetivos
- Implementar la estructura de datos Árbol Binario de Búsqueda (BST).
- Integrar el árbol BST en la clase Catalogo para optimizar la búsqueda por nombre.
- Realizar pruebas de rendimiento y recorridos (Inorder, Preorder, Postorder).

#### Historias de usuario
- Como usuario, quiero buscar juegos por nombre con un tiempo de respuesta optimizado mediante un árbol de búsqueda.

#### Criterios de aceptación
- La estructura ArbolBST debe permitir la inserción y búsqueda por clave de nombre.
- El método de búsqueda delega en el BST logrando un tiempo promedio O(log n).
- Generar el informe de análisis empírico (docs/07-analisis-tp3.md) registrando la altura del árbol, recorridos y comparativa de tiempos de búsqueda.

#### Retrospectiva
Que salió bien:
La integración del BST funcionó correctamente sin alterar la interfaz de la Terminal.
Se generó el analisis de rendimiento.
Que se puede mejorar:
Se corre el riesgo de degeneracion del arbol BST, se planea mejorar a un árbol AVL.

### TP-4 y TP-5:
#### Objetivos
- Implementar un árbol AVL para buscar juegos por nombre.
- Comparar el BST y el AVL.
- Implementar un árbol general para representar la jerarquía de categorías de juegos de mesa.
- Integrar la exploración de categorías con el catálogo y la terminal.

#### Historias de usuario
- Como usuario, quiero buscar un juego por nombre de manera eficiente, aunque los datos se inserten en orden.
- Como usuario, quiero elegir un grupo y una categoría para encontrar juegos relacionados sin escribir el nombre exacto de la categoría.

#### Criterios de aceptación
- El AVL debe permitir insertar y buscar juegos mediante el nombre como clave e incluir los cuatro casos de rotación.
- El catálogo debe utilizar el AVL para buscar juegos por nombre.
- El árbol general debe contener la raíz, grupos y las 80 categorías del dataset.
- El árbol debe permitir buscar nodos y realizar recorridos en amplitud, preorder y postorder.
- El catálogo debe indicar los grupos y las categorías de cada grupo.

#### Retrospectiva
Se integró el AVL al catálogo y se comprobó desde la terminal la búsqueda de juegos existentes e inexistentes. Se comprobó la diferencia de altura entre el BST y el AVL con diez claves ordenadas.  
El árbol general se integró a la busqueda por categorías. La selección numérica facilita la búsqueda y evita errores al escribir los nombres. La prueba confirmó que el árbol contiene las 80 categorías organizadas en nueve grupos.  
Fue dificil organizar las 80 categorías en grupos que fueran representativos y tuvieran tamaños equilibrados. También se preparó un dataset con las categorías traducidas y se quitaron los registros que no tenían categoría.

### TP-6 y TP-7:
#### Objetivos
- Implementar manualmente un MaxHeap para obtener los juegos con mayor rating.
- Integrar el Top 10 al catálogo y a la terminal.
- Representar las relaciones entre juegos mediante un grafo no dirigido.
- Construir el grafo usando las categorías y mecánicas compartidas por los juegos.

#### Historias de usuario
- Como usuario quiero consultar los 10 juegos mejor calificados en rating para identificar los mas destacados.
- Como usuario quiero que el sistema relacione juegos con categorías y/o mecánicas compartidas para poder explorar esas conexiones en una etapa posterior.

#### Criterios de aceptación
- El MaxHeap debe estar implementado manualmente.
- La prioridad debe ordenar por rating descendente y resolver empates por nombre alfabético.
- El catálogo debe devolver hasta 10 juegos, o todos los disponibles si hay menos de 10.
- La consulta del Top 10 debe operar sobre una copia del heap para conservar la estructura original.
- Cada juego debe representarse como un vértice del grafo.
- Dos juegos deben conectarse si comparten al menos una categoría o mecánica.
- El grafo debe ser no dirigido y guardar en ambas direcciones cada arista.
- El peso de una arista debe ser inversamente proporcional a la cantidad de categorías y mecánicas compartidas: a más elementos compartidos menor costo.
- El grafo debe construirse después de cargar todos los juegos.

#### Retrospectiva
Se integró el MaxHeap al catálogo y a la terminal para consultar el Top 10 por rating. También se definió el grafo como una representación de las relaciones entre juegos a partir de categorías y mecánicas compartidas.  
Se trabajo con el dataset para traducir y corregir mecánicas para los siguientes TPS.


### TP-8:
#### Objetivos
- Implementar BFS y DFS sobre el grafo de juegos relacionados.
- Integrar ambos recorridos a la terminal como demostraciones.
- Analizar sus diferencias y complejidad.

#### Historias de usuario
- Como usuario, quiero explorar los juegos alcanzables desde uno elegido usando BFS.
- Como usuario, quiero explorar las conexiones desde un juego usando DFS.

NOTA:  
En el proyecto actual no es posible incorporar BFS como respuesta genuinamente útil a una demanda del usuario. Debido a la gran cantidad de juegos que comparten al menos una categoria o mecanica con otro juego determinado y a que estas representan las aristas, una recomendacion de juegos vecinos inmediatos por medio de un BFS genera una salida muy extensa. Adicionalmente al ser un grafo ponderado con pesos variables tampoco resuelve mínimo camino.  
Se incorpora como función demostración a fin de cumplir con el TP correspondiente.  
En el proyecto actual tampoco es posible incorporar DFS como respuesta genuinamente útil a una demanda del usuario. Los ciclos dentro del grafo no se consideran de utilidad real para la consulta del usuario.  
Se incorpora como función demostración a fin de cumplir con el TP correspondiente.  
Al ser un grafo conexo ambos recorridos devuelven la totalidad del catalogo de juegos pero con un orden diferente. Una salida tan extensa tampoco representa una informacion de utilidad para un usuario que consulte por un juego puntual.


#### Criterios de aceptación
- BFS debe visitar primero los vecinos directos y continuar por niveles.
- DFS debe explorar en profundidad los vértices alcanzables.
- El catálogo debe traducir el nombre ingresado al vértice y devolver los juegos recorridos.
- La terminal debe ofrecer BFS en la opción 6 y DFS en la opción 7.
- La documentación debe describir los recorridos y su complejidad O(V + E).

#### Retrospectiva
Se implementaron BFS y DFS iterativo y se conectaron con el grafo, el catálogo y la terminal. Se documentó que ambos recorridos visitan los juegos alcanzables y no consideran los pesos de las aristas.
No fue posible incorporar los recorridos como respuestas a una demanda del usuario que resultara órganica dentro del proyecto actual.

Qué se puede mejorar:
En el dataset actual, la red puede conectar muchos juegos y las demostraciones pueden producir una salida extensa.

### TP-9:
#### Objetivos
- Implementar Dijkstra para encontrar el camino de menor costo entre dos juegos.
- Integrar la ruta y su costo a la terminal.
- Definir e informar el significado del costo usado en el dominio.

#### Historias de usuario
- Como usuario, quiero ingresar dos juegos y ver la secuencia que los conecta con el menor costo acumulado.

Nota:  
Dentro del proyecto actual, el camino mínimo entre dos juegos devuelve el o los juegos con mas categorias y mecanicas compartidas que unen a los dos juegos ingresados. No es considerado como una función de utilidad real dentro del proyecto actual ya que una recomendacion que requiera ingresar un solo juego y evalue a vecinos directos por peso resulta mas óptimo.  
Se incorpora como función demostración a fin de cumplir con el TP correspondiente.

#### Criterios de aceptación
- El algoritmo debe usar los pesos positivos del grafo.
- El catálogo debe convertir los nombres ingresados en vértices y traducir la ruta obtenida a juegos.
- La terminal debe mostrar la ruta y el costo total en la opción 8.
- La prueba controlada debe obtener la ruta [0, 2, 3] y costo 1.5.
- La documentación debe explicar el costo y la complejidad de Dijkstra.

#### Retrospectiva
Se integró Dijkstra con el grafo ponderado y el catálogo. El test obtuvo la ruta y el costo esperados. Se definió el costo como la suma de los pesos de las aristas, donde cada peso es inversamente proporcional a la cantidad de categorias y mecánicas compartidas.
Dentro del proyecto actual el camino mínimo no fue incorporado como una funcion que responda a una solicitud del usuario. La recomendación por similitud entre dos juegos fue resuelta en la función 5, por medio de una consulta directa a la función "vecinos" del grafo y se otorga prioridad por peso, rating y orden alfabético respectivamente.

