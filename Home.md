> a) Descripción del problema:

El   proyecto   consiste   en   el   diseño   e   implementación   de   un   nuevo   tipo   de   dato   en   C++   denominado   MPointer.  MPointer   es   una   clase   template   (MPointer<T>)   que   encapsula   un   puntero.   Su   labor   consiste   en   crear   una  biblioteca   para   MPointer   que   pueda   ser   utilizada   por   cualquier   programador   para   el   desarrollo   de   una   aplicación en C++.

> b) Planificación y administración del proyecto:

   > b.1) Lista de Features:

   *Implementar clases que encapsulen el uso de punteros en C++:

      a)Utilizada por: Administrador

      b)Frecuencia: Frecuente

      c)Criticidad:Alta
*Yo como Usuario quiero un biblioteca MPointer que pueda ser usada por cualquier programador para                    desarrollar aplicaciones en C++:

      a)Utilizada por:Usuario

      b)Frecuencia:Frecuente

      c)Criticidad:Alta
*Yo como Usuario quiero que MPointer<T> tenga al menos un atributo de tipo T

      a)Utilizada por:Usuario

      b)Frecuencia:Frecuente

      c)Criticidad:Alta
*Yo como Usuario quiero que el programador use la biblioteca de la siguiente manera: MPointer<int> myPtr = MPointer<int>::New();

      a)Utilizada por:Usuario

      b)Frecuencia:Frecuente

      c)Criticidad:Media
*Yo como Usuario quiero que el programador almacene el dato utilizando: *myPtr = 5.

      a)Utilizada por:Usuario

      b)Frecuencia:Frecuente

      c)Criticidad:Media
*Yo como Usuario quiero que el programador obtenga el valor guardado en myPtr utilizando: int valor = &myPtr;

      a)Utilizada por:Usuario

      b)Frecuencia:Frecuente

      c)Criticidad:Media
*Yo como Usuario quiero que el operador = verifique el tipo de los operándos:

      a)Utilizada por:Administrador

      b)Frecuencia:Frecuente

      c)Criticidad:Media
*Yo como Usuario quiero que si ambos operandos son MPointer, copie el puntero y el id de MPointer dentro del GC

      a)Utilizada por:Administrador

      b)Frecuencia:Frecuente

      c)Criticidad:Media
*Yo como Usuario quiero que si el operando de la derecha es de tipo distinto a MPointer, se verifique si el tipo es el mismo a lo interno de MPointer. De ser así, se guarde el valor en el puntero interno.

      a)Utilizada por:Administrador

      b)Frecuencia:Poco Frecuente

      c)Criticidad:Media
*Yo como Usuario quiero que el operador & se sobrecargue y obtenga el valor guardado.

      a)Utilizada por:Usuario

      b)Frecuencia:Frecuente

      c)Criticidad:Media
*Yo como Administrador quiero que antes de usar MPointer, el programador inicialice la clase singleton MPointerGC, y que esta se ejecute como un thread cada cierto tiempo.

      a)Utilizada por:Administrador

      b)Frecuencia:Frecuente

      c)Criticidad:Alta
*Yo como Administrador quiero que cada vez que se llame al método New, se guarde la dirección de memoria de la instancia de MPointer dentro de la clase MPointerGC.

      a)Utilizada por:Administrador

      b)Frecuencia:Frecuente

      c)Criticidad:Media
* Yo como usuario quiero que MPointerGC tenga una lista enlazada donde guarde direcciones de memoria de los MPointer conocidos.


      a)Utilizada por:Administrador

      b)Frecuencia:Frecuente

      c)Criticidad:Alta
*Yo como Usuario quiero que MPointerGC brinde a la instancia MPointer un id auto generado.

      a)Utilizada por:Usuario

      b)Frecuencia:Frecuente

      c)Criticidad:Media
*Yo como Administrador quiero que el destructor de MPointer llame a MPointerGC para indicar que la referencia se ha destruído.

      a)Utilizada por:Administrador

      b)Frecuencia:Poco Frecuente

      c)Criticidad:Media
*Yo como Administrador quiero que cuando el conteo de referencias llegue a cero, el MPointerGC lo libere, para evitar memoryLeaks.

      a)Utilizada por:Administrador

      b)Frecuencia:Poco Frecuente

      c)Criticidad:Media
*Yo como Usuario quiero que haya además un server, que al iniciar pase con parámetro la cantidad de bytes que debe reservar.

      a)Utilizada por:Usuario

      b)Frecuencia:Frecuente

      c)Criticidad:Alta
*Yo como Administrador quiero que el server haga un único malloc y guarde la referencia al inicio de la memoria reservada.

      a)Utilizada por:Administrador

      b)Frecuencia:Frecuente

      c)Criticidad:Alta
*Yo como Administrador quiero que el programador llame a MPointer_init pasando como parámetro el IP y puerto del servidor.

      a)Utilizada por:Usuario

      b)Frecuencia:Frecuente

      c)Criticidad:Media
*Yo como Usuario quiero que cuando el programador llama al método New, en lugar de hacer malloc para el dato, envié un mensaje al servidor solicitando memoria para almacenar el dato.

      a)Utilizada por:Administrador

      b)Frecuencia:Frecuente

      c)Criticidad:Alta
*Yo como Usuario quiero que el servidor al recibir una solicitud de creación de memoria, utilice el mapa de memoria para encontrar un espacio en el heap y crear una nueva entrada en el mapa de memoria.

      a)Utilizada por:Administrador

      b)Frecuencia:Frecuente

      c)Criticidad:Media
*Yo como Administrador quiero que el programador al asignar un valor al MPointer, se envíe un mensaje al server indicando que salve el valor en memoria.

      a)Utilizada por:Usuario

      b)Frecuencia:Frecuente

      c)Criticidad:Media


*Historias de usuario:

         1) Yo como Administrador quiero implementar clases que encapsulen el uso de punteros en C++
         2) Yo como Usuario quiero un biblioteca MPointer que pueda ser usada por cualquier programador para                    desarrollar aplicaciones en C++.
         3) Yo como Usuario quiero que MPointer<T> tenga al menos un atributo de tipo T*
         4) Yo como Usuario quiero que el programador use la biblioteca de la siguiente manera: MPointer<int> myPtr = MPointer<int>::New();
         5) Yo como Administrador quiero que al reservar memoria para MPointer, se reserve para almacenar un int.
         6) Yo como Usuario quiero que el programador almacene el dato utilizando: *myPtr = 5.
         7) Yo como Usuario quiero que el programador obtenga el valor guardado en myPtr utilizando: int valor = &myPtr;
         8) Yo como Usuario quiero que el operador = verifique el tipo de los operándos.
         9) Yo como Usuario quiero que si ambos operandos son MPointer, cope el puntero y el id de MPointer dentro del GC.
         10) Yo como Usuario quiero que si el operando de la derecha es de tipo distinto a MPointer, se verifique si el tipo es el mismo a lo interno de MPointer. De ser así, se guarde el valor en el puntero interno.
         11) Yo como Usuario quiero que el operador & se sobrecargue y obtenga el valor guardado.
         12) Yo como Administrador quiero tener un destructor que libere la memoria del pointer guardado internamente.
         13) Yo como Administrador quiero que antes de usar MPointer, el programador inicial ice la clase singleton MPointerGC, y que esta se ejecute como un thread cada cierto tiempo.
         14) Yo como Administrador quiero que cada vez que se llame al método New, se guarde la dirección de memoria de la instancia de MPointer dentro de la clase MPointerGC.
         15) Yo como usuario quiero que MPointerGC tenga una lista enlazada donde guarde direcciones de memoria de los MPointer conocidos.
         16) Yo como Usuario quiero que MPointerGC brinde a la instancia MPointer un id auto generado.
         17) Yo como Administrador quiero que el destructor de MPointer llame a MPointerGC para indicar que la referencia se ha destruído.
         18) Yo como Administrador quiero que cuando el conteo de referencias llegue a cero, el MPointerGC lo libere, para evitar memoryLeaks.
         19) Yo como Usuario quiero que haya además un server, que al iniciar pase con parámetro la cantidad de bytes que debe reservar.
         20) Yo como Administrador quiero que el server haga un único malloc y guarde la referencia al inicio de la memoria reservada.
         21) Yo como Administrador quiero que el programador llame a MPointer_init pasando como parámetro el IP y puerto del servidor.
         22) Yo como Usuario quiero que cuando el programador llama al método New, en lugar de hacer malloc para el dato, envié un mensaje al servidor solicitando memoria para almacenar el dato.
         23) Yo com Usuario quiero que el servidor al recibir una solicitud de creación de memoria, utilice el mapa de memoria para encontrar un espacio en el heap y crear una nueva entrada en el mapa de memoria.
         24) Yo como Administrador quiero que el programador al asignar un valor al MPointer, se envíe un mensaje al server indicando que salve el valor en memoria.
         
         
> b.3) Distribución de historias de usuario por criticalidad:
![](https://scontent-mia3-2.xx.fbcdn.net/v/t1.0-9/42376863_1553696324775791_3546385505971077120_o.jpg?_nc_cat=101&oh=1a7968a5cd96f75f35df3fb23a1dd8b2&oe=5C58C99B)

> b.4) Plan de Iteraciones:

> Minimal System Span:
   
   Inicializar la clase Singleton MPointerGC, y que se ejecute como un thread. Administrador. Frecuente. Alta. 4 horas.

   Implementar clases que encapsulen el uso de punteros. Administrador. Frecuente. Alta. 3 horas.

   Guardarla dirección de memoria e la instancia de Pointer dentro de la clase MPointerGC. Administrador. Frecuente. Media.3 horas.

   Liberación de memoria para evitar memoryLeaks. Admisnitrador. Poco Frecuente. Media. 5 horas.

   Iniciar pasando como parámetro la cantidadd de bytes que debe reservar. Usuario. Frecuente. Alta. 3 horas.

   Llamar a MPointer_init pasando como parámetro al IP y puerto del servidor. Usuario. Frecuente. Media. 5 horas.


> Segundo Span:
   
   Hacer un único malloc y guardar la referencia al inicio de la memoria reservada. Administrador. Frecuente. Alta. 4 horas.

   Utilizar el mapa de memoria para encontrar un espacio en el heap y crear una nueva entrada en el mapa de memoria. Administrador. Frecuente. Media. 8 horas.
   
   Enviar un mensaje al servidor solicitando memoria para almacenar el dato. Administrador. Frecuente. Alta. 5 horas. 5 horas.

> Tercer Span:

   Copiar el puntero y el id de Pointer dentro del GC. Administrador. Frecuente. Media. 4 horas.

   Verificar si el tipo de dato es el mismo a lo interno de MPointer. Administrador. Poco Frecuente. Media. 5 horas.

   Enviar un mensaje al server indicando que salve el valor en memoria. Usuario. Frecuente. Media. 5 horas.


> b.5) Tareas de historias de usuario:
 
1.     Sebastián: 
         1) Yo como Administrador quiero implementar clases que encapsulen el uso de punteros en C++
         + Para ello se crea la clase MPointer, la cual simula un puntero con ciertas características adicionales
         2) Yo como Usuario quiero un biblioteca MPointer que pueda ser usada por cualquier programador para                   desarrollar aplicaciones en C++.
         + Se crea clase MPointer a manera de biblioteca
         3) Yo como Usuario quiero que MPointer<T> tenga al menos un atributo de tipo T*
         + En la clase MPointer<T> se incluye un atributo tipo T* que es un puntero a un dato, el dato de la clase
         4) Yo como Usuario quiero que el programador use la biblioteca de la siguiente manera: MPointer<int> myPtr = MPointer<int>::New();
         + En lugar de utilizar el constructor de la clase para crear un objeto de esta, se llama a este método para crearlo
         5) Yo como Administrador quiero que al reservar memoria para MPointer, se reserve para almacenar un int.
         + Una vez que se crea un objeto de tipo MPointer,primero se reserva la memoria para guardar lo necesario.
         6) Yo como Usuario quiero que el programador almacene el dato utilizando: *myPtr = 5.
         + Para ello se sobrecarga el operador "=".
         7) Yo como Usuario quiero que el programador obtenga el valor guardado en myPtr utilizando: int valor = &myPtr;
         + Para ello se sobrecarga el operador "&".
         8) Yo como Usuario quiero que el operador = verifique el tipo de los operandos.
         + Se sobrecarga el operador "=".

2.     Isaac:
        
         9) Yo como Usuario quiero que si ambos operandos son MPointer,copie el puntero y el id de MPointer dentro delGC.
         + Su usa una lista MPointerGC la cual almacena objetos de tipo MPointer.
         10) Yo como Usuario quiero que si el operando de la derecha es de tipo distinto a MPointer, se verifique si el tipo es el mismo a lo interno de MPointer. De ser así, se guarde el valor en el puntero interno.
         + Para tal fin se sobrecarga el operando "=".
         11) Yo como Usuario quiero que el operador & se sobrecargue y obtenga el valor guardado.
         + Se usa el método indicado para sobrecargar el operador "&" para retornar el valor guardado el cual es un valor al que apunta el MPointer en cuestión.
         12) Yo como Administrador quiero tener un destructor que libere la memoria del pointer guardado internamente.
         + Se utiliza el ~MPointer(). 
         13) Yo como Administrador quiero que antes de usar MPointer, el programador inicialice la clase singleton MPointerGC, y que esta se ejecute como un thread cada cierto tiempo.
         + Este singleton hace que solo sea posible una única instancia a la clase MPointerGC.
         14) Yo como Administrador quiero que cada vez que se llame al método New, se guarde la dirección de memoria de la instancia de MPointer dentro de la clase MPointerGC.
         + Cada vez que se crea un nuevo MPointer con el método New,este internamente lo agrega en la lista de MPointer´s, MPointerGC.
         15) Yo como usuario quiero que MPointerGC tenga una lista enlazada donde guarde direcciones de memoria de los MPointer conocidos.
         + El método New de MPointer se encarga de crear el objeto MPointer y agregarlo la lista MPointerGC.
         16) Yo como Usuario quiero que MPointerGC brinde a la instancia MPointer un id auto generado.
         + Este ID corresponde a las posiciones que tomen los MPointer´s conforme entren a la lista.

3.     Gabriel:

         17) Yo como Administrador quiero que el destructor de MPointer llame a MPointerGC para indicar que la referencia se ha destruído.
         + El método ~MPointer() llama al método para remover de la clase MPointerGC para que elimine el objeoto MPointer indicado de la lista.
         18) Yo como Administrador quiero que cuando el conteo de referencias llegue a cero, el MPointerGC lo libere, para evitar memoryLeaks.
         + El MPointerGC lleva el control del número de referencias de cada uno de los objetos que tiene alamacenados.
         19) Yo como Usuario quiero que haya además un server, que al iniciar pase con parámetro la cantidad de bytes que debe reservar.
         + Una vez que se inicia el server se le pasa como parámetro la cantidad de bytes con los que se debe hacer el malloc para la memoria que se va a utilizar para los MPointers.
         20) Yo como Administrador quiero que el server haga un único malloc y guarde la referencia al inicio de la memoria reservada.
         + Para ello se utiliza un atributo de tipo MPointer llamado "heap" el cual apunta al malloc  que se se crea cuando se inicia el server.
         21) Yo como Administrador quiero que el programador llame a MPointer_init pasando como parámetro el IP y puerto del servidor.
         + Para establecer contacto con el server se llama al mismo con el IP y el número de puerto.
         22) Yo como Usuario quiero que cuando el programador llama al método New, en lugar de hacer malloc para el dato, envié un mensaje al servidor solicitando memoria para almacenar el dato.
         + Una vez que se llama al método New de MPointer se envía un mensaje al server solicitando espacio en la memoria, se crea un objeto MPointer y se agrega a otro atributo de la clase "Mapa_Memoria" llamado "lista_memoria" y este MPointer se apunta a una dirección del espacio de memoria al cual apunta el "heap", determinada por una variable llamada "contador_direcciones" que se encuentra en el server.
         23) Yo com Usuario quiero que el servidor al recibir una solicitud de creación de memoria, utilice el mapa de memoria para encontrar un espacio en el heap y crear una nueva entrada en el mapa de memoria.
         + Al recibir una solicitud de reserva de memoria se utiliza la variable "contador_direcciones" del server para verificar a que dirección de las contempladas por el heap apuntará el nuevo MPointer que se crea.
         24) Yo como Administrador quiero que el programador al asignar un valor al MPointer, se envíe un mensaje al server indicando que salve el valor en memoria.
         + El server al recibir una petición de cambiar la infomación de alguno de los MPointer´s almacenados en el servidor se va a la "lista_memoria" busca el MPointer que coincida con el ID que se pasó como parámetro para la búsqueda y cuando se encuentre dicha coincidencia se va a la dirección a la cual apunta dicho MPointer y se cambia su valor por el nuevo valor que se pasó como parámetro.


> c) Diagrama de clases: 
![](https://scontent-mia3-2.xx.fbcdn.net/v/t1.0-9/42482982_1553674518111305_8007106851327967232_o.jpg?_nc_cat=105&oh=e842c37a3cce692e5549e417c33333fe&oe=5C1576C1)

> d) Descripción de las estructuras desarrolladas:

  d.1) MPointer

El MPointer es una estructura que emula a un puntero convencional con la diferencia de que tiene ciertos atributos como:

*  _T *data:_
Es un atributo de tipo template el cual almacena el dato del MPointer.
*  _int Dato:_
Este atributo de tipo entero también sirve para almacenar el dato del MPointer pero para condiciones específicas en las que no se puede usar el atributo "data".
*  _int id:_
Guarda el valor del ID que sirve para identificar a cada objeto de tipo MPointer.
*  _MPointerGC static *pointerGC:* _
Funciona como puntero a una lista de conformada por MPointers.

Además, este biblioteca "MPointer" permite sobreescribir ciertos operadores como el "=" y el "&", para que actúe como un puntero con un uso mucho más sencillo y natural.
Contempla los siguientes métodos:

* MPointer():constructor de la clase MPointer
* ~MPointer():destructor de la clase.
* MPointer<T> static New():método que sirve para crear un nuevo objeto MPointer.
* void setID(int ID):recibe un parámetro de tipo entero y toma ese valor para que sea el ID del objeto MPointer.
* int getID():retorna el valor del atributo ID del MPointer.
* void set_dato(T dato):recibe un parámetro de tipo template y se lo asigna al atributo data.
* int get_dato():devuelve el valor del atributo data.
* T &(operator *()):método para sobreescribir la función del operador &.
* T operator &():método para sobreescribir la función del operador &.
* void operator =(MPointer<T>):método para sobreescribir la función del operador =.
* void operator =(T):método para sobreescribir la función del operador =.

 d.2) Linked List:

Esta estructura es como su nombre lo indica una lista enlazada, la cual está compuesta por los siguientes atributos:

* _int size:_ representa el tamaño de la lista enlazada.
* _MPointer<T> *head:_ es un puntero que apunta al inicio de la lista enlazada.

Cuenta con los siguientes métodos:

* LinkedList():constructor de la clase
* void add(T data):agregar un dato de tipo template a la lista.
* void remove(int index):remover un elemento de la lista, en el cual, su ID de elemento coincide con el parámetro int que se recibió.
* T get(int index):retornar el elemento de la lista cuyo ID coincide con el parámetro de tipo int que se recibe.

> e) Descripción de Algoritmos desarrollados:

**Mapa_Memoria**

La clase "Mapa_Memoria" es la encargada de manejar el alamacenmiento de objetos de tipo MPointer en el server. Su trabajo consiste en transformar las solicitudes que lleguen al servidor en referencias a memoria para su posterior uso, además del control de las distintas referencias a memoria.

La clase Mapa_Memoria tiene los siguientes atributos y métodos:

**Atributos**
 * MPointer<T> *heap
*  LinkedList< MPointer<T> *> *lista_memoria

**Métodos**

* Mapa_Memoria(int size_heap)
* int reservar_memoria(int ID,int contador_direcciones,int A)
* void asignar_dato(int ID,int dato)
* T obtener_dato(int ID)
* MPointer<T>* buscar_MPointer(int ID)

Su funcionamiento es el siguiente:

Cuando se levanta el server se ejecuta inmediatamente el método "Mapa_Memoria" el cual es el constructor de la clase,en este método lo que se hace es crear un objeto del tipo LinkedList y se le asigna al atributo lista_memoria, además el atributo heap apunta un malloc de un tamaño definido por el parámetro "size_heap" que se pasa al constructor.

Cuando el servidor recibe una solicitud de crear un nuevo MPointer llama al método "reservar_memoria" el cual crea un nuevo MPointer,se le asigna un ID a este nuevo objeto,se apunta el nuevo MPointer a la primera dirección del heap,luego este MPointer es agregado a "lista_memoria" y finalmente se incrementa el número de dirección para que el próximo MPointer que se cree apunte a esta nueva dirección de memoria en el heap.

Si el server recibe una solicitud para modificar la información de alguno de los MPointer se ejcuta el método "asignar_dato" el cual comienza a buscar en "lista_memoria" algún MPointer que tenga un ID que coincida con el ID pasado como parámetro al método,una vez encontrada dicha igualdad se procede a cambiar el dato del MPointer por el parámetro "dato" que se pasa a la función.

Los métodos "obtener_dato" y "buscar_MPointer" a partir de un parámetro ID buscan el MPointer que contiene el atributo ID que coincida con este y retornan el dato del MPointer y el MPointer respectivamente. 

En síntesis, la clase Mapa_Memoria lo que hace es formar una lista de MPointers y cada uno apunta a una dirección específica en el heap,esta dirección es administrada por el server y este lleva el control de las direcciones que se asignan para cada nuevo MPointer que apunta al heap.

> f) Problemas desarrollados:

      a) Problema 1
 Al principio al intentar compilar el programa se obtenia un error de arquitectura, esto se soluciono cambiando de sistema operativo porque al principio se estaba trabajando con MacOS y al usar Ubuntu no se volvio a presentar este problema.

      b) Problema 2
 En unas ocasiones el IDE presentaba lag y al compilar el programa se obtenia que algunos metodos de los objetos ya no estaban declarados, para solucionar esto se metieron los .cpp de las clases MPointer y MPointerGC en un mismo .cpp para evitar que se referencien una a la otra si no que esten en un mismo archivo en que no haya que incluir una en la otra.