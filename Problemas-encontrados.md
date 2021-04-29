* A la hora de trabajar con la parte gráfica, más específicamente con la sección del RAM Viewer, en el caso de que se desee actualizar el último elemento, esta acción generará problemas. Por motivos desconocidos, la biblioteca que se está utilizando no toma de manera correcta losindices de la lista que se está mostrando, lo que impide el acceso al último de estos.

* Más que un problema que no se pudo solucionar, es una solución que se aplicó no de la manera planeada, pero que aún así funciona. Al reutilizar memoria de los 10MB principales que se generaron al inicio, el espacio donde se sobreescribirá la variable no sera el inicio del bloque de memoria, sino que espezará por el ultimo espacio libre que encuentre, así hasta encontrar los bytes continuos necesarios para guardar la infomación.

* No se fue capaz de agregar los números a las lineas del interprete. Esto se debe a que todas las maneras que se intentaron para implimentarlas resultaban en otra gran diversidad de problemas; las mismas no se eliminaba, al realizar un scroll por el cuadro de texto estas no se movian, etc... Por lo que la idea de implementarlas se desechó.

* La implementación de los sockets resultó más difícil de lo que se esperaba. Los mismo debieron de ser implementado de manera que el servido y el cliente fueran "apagados" y "encendidos" constantemente para conseguir su correcto funcionamiento. De haberse realizado esto, el cliente por ejemplo, no dejaria a la parte gráfica realizar su trabajo.

