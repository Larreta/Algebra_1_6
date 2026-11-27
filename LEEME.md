# Álgebra 1.6 · Aula de sistemas

Proyecto independiente basado en las seis imágenes de Kolman: **59 didácticos, 14 teóricos y 16 MATLAB**, 89 ejercicios completos con todos sus incisos. No modifica los proyectos de las secciones anteriores.

## Empieza aquí

1. Extrae **Algebra_1_6_GitHub.zip** con «Extraer todo». Conserva juntos los archivos.
2. Abre **index.html** con Chrome o Edge. Funciona sin conexión y sin instalaciones.
3. Escoge un ejercicio a la izquierda. La portada contiene una introducción para quien empieza desde cero.
4. Lee la explicación completa o selecciona «Estudiar un paso por vez».
5. En computadora, el laboratorio aparece a la derecha; en móvil, debajo. «Ir al laboratorio» permite llegar directamente.

## Cómo aprender con el laboratorio

Cada fila representa una ecuación. Las columnas conservan el orden de las incógnitas y la barra separa el término independiente. Cambiar una ecuación exige transformar su fila COMPLETA, también la última columna.

**Siguiente** muestra una acción: leer una ecuación, elegir una operación reversible, seleccionar una columna, calcular un múltiplo, sumarlo a la entrada anterior o guardar el nuevo valor. En un intercambio, se copian los valores de ANTES, no los que ya se cambiaron. Las filas que no se modifican se conservan visibles. Los valores que todavía no se calcularon aparecen como `?`.

**Anterior** deshace el último avance. **Reiniciar** borra el progreso del caso actual. **Inciso o caso** elige una tarea; **Operación** permite practicar un paso intermedio. Saltar a una operación muestra sus datos de entrada para que puedas trabajar, pero no marca como realizadas las cuentas omitidas. Al terminar un caso, la misma flecha continúa con el siguiente. **Reproducir** avanza automáticamente y permite pausar; el selector de ritmo cambia el intervalo.

Las ayudas para completar una casilla u operación solo actúan cuando las solicitas. El recorrido normal muestra todas las cuentas. Cada ejercicio teórico abre un recorrido del argumento formal; sus ejemplos se identifican como ilustraciones y no sustituyen la demostración.

## Qué significa la respuesta

- Una fila `0 = número no nulo` implica que no hay solución.
- Sin contradicción y con pivote en cada incógnita, la solución es única.
- Si hay variables libres sobre los reales, los parámetros describen infinitas soluciones.
- En **F₂**, cada parámetro solo vale 0 o 1: se enumeran todas las soluciones del conjunto FINITO. Se usa módulo 2; 1+1=0 y restar equivale a sumar.

Se sigue la definición de Kolman: los pivotes deben valer 1 también en la forma escalonada simple. Una forma reducida cumple además que cada columna pivote tiene ceros en todas las otras filas.

## Gráficos y exploración

Los sistemas de dos y tres incógnitas dibujan sus rectas o planos una ecuación por avance. El punto calculado aparece al terminar la reducción. Las operaciones conservan el conjunto solución, por lo que se sigue mostrando el sistema original. No se inventa una proyección cartesiana para cuatro o cinco incógnitas: en esos casos se trabaja con la matriz y la solución exacta.

Los ejercicios de interpolación muestran los puntos dados y añaden el polinomio al completar las cuentas. Los de cálculo comparan función y polinomio en el punto solicitado. La placa térmica conserva sus fronteras y mantiene las temperaturas interiores pendientes hasta completar el cálculo. El ejercicio 52 permite recorrer los 91 planes enteros de producción con el control del parámetro.

Arrastra, acerca con la rueda y utiliza la barra del gráfico. En 3D puedes girar la cámara. Los PDF muestran las figuras finales como referencia; la construcción por pasos está en la web.

## Descargas

- **PDF completo 1.6**: los 89 ejercicios, índice y marcadores.
- **PDF del ejercicio**: todos los incisos del seleccionado.
- **Códigos MATLAB**: 16 archivos `.m` y los auxiliares educativos `reduce.m` y `binreduce.m`.
- **Fuente LaTeX**: texto y fórmulas editables. El PDF ya viene preparado; para editar y compilar la fuente se puede usar LuaLaTeX con las fuentes indicadas o adaptarlas a la instalación.
- **Fuentes para VS Code**: proyecto independiente, motor exacto, interfaz, recursos y pruebas.

Los códigos MATLAB están preparados para ese programa; el navegador explica y reproduce su matemática, pero no ejecuta MATLAB. `reduce` y `binreduce` son auxiliares del material computacional, no funciones básicas de MATLAB. Se incluyen implementaciones locales documentadas. **ML.14:** como las imágenes no incluyen el programa original ni sus demostraciones, se suministran tres demostraciones propias, expresamente identificadas; no se presentan como una transcripción de ese programa.

## Publicar por separado en GitHub Pages

1. Crea un repositorio público NUEVO, por ejemplo **Algebra_1_6**. Conserva los repositorios anteriores.
2. En el nuevo repositorio: **Add file → Upload files → choose your files**. Sube `index.html` desde la carpeta extraída.
3. En el primer cuadro de **Commit changes**, escribe `Agregar sección 1.6`. Deja seleccionada la rama principal y pulsa el botón verde.
4. Repite para los demás archivos, **uno por subida y por commit**. La lista exacta está en **ARCHIVOS_GITHUB.txt**. Todos van en la raíz, juntos; conserva `.nojekyll` y los nombres de los archivos.
5. **Fuentes_VSCode.zip se mantiene como ZIP** para su descarga. No tienes que crear carpetas MATLAB en GitHub. El ZIP exterior se extrae; subirlo como único archivo no publica la página.
6. En **Settings → Pages**, Source: **Deploy from a branch**. Branch: **main**, carpeta **/(root)**. Pulsa **Save**. Si tu rama principal tiene otro nombre, selecciónala.
7. Abre el enlace que GitHub muestre al terminar la publicación. Con el usuario `Larreta` y ese nombre de repositorio sería `https://larreta.github.io/Algebra_1_6/`.
8. Comprueba un ejercicio y su PDF individual. Si falta una descarga, verifica que el archivo `.js` correspondiente esté junto a `index.html` y mantenga su nombre.

Los archivos públicos individuales tienen menos de 25 MiB. La página no necesita servidor Python, Git LFS ni servicios externos para representar fórmulas o descargar PDF.

## VS Code y regeneración

Extrae `Fuentes_VSCode.zip` en otra carpeta y ábrela con **Archivo → Abrir carpeta**. El proyecto incluye la página lista para usar. Para regenerar su contenido y documentos, sigue **DESARROLLO.md**. El motor usa SymPy con fracciones y expresiones exactas; los decimales se reservan para los gráficos.

## Referencias de comprobación

Los ejercicios y sus datos proceden de las imágenes suministradas. Se contrastaron la definición de forma escalonada, el corolario 1.1 y la observación tras el ejemplo 12 con Kolman y Hill, en la copia de [ESPOL](https://blog.espol.edu.ec/srpinarg/files/2014/05/Kolman-Hill-8%C3%82%C2%B0-Edici%C3%83%C2%B3n.pdf). Las soluciones, demostraciones y explicaciones se desarrollaron para este proyecto.

Los comportamientos numéricos se contrastan con la documentación oficial de [rref](https://www.mathworks.com/help/matlab/ref/rref.html) y [mldivide](https://www.mathworks.com/help/matlab/ref/double.mldivide.html). Una salida numérica de `A\b` no prueba que un sistema singular tenga solución: ML.13 enseña a comprobar el residuo y la inconsistencia exacta.
