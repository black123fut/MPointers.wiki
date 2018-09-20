**Descripción del problema:**

El   proyecto   consiste   en   el   diseño   e   implementación   de   un   nuevo   tipo   de   dato   en   C++   denominado   MPointer.  MPointer   es   una   clase   template   (MPointer<T>)   que   encapsula   un   puntero.   Su   labor   consiste   en   crear   una  biblioteca   para   MPointer   que   pueda   ser   utilizada   por   cualquier   programador   para   el   desarrollo   de   una   aplicación en C++.

**Descripción de las estructuras desarrolladas:**

* **Mpointer**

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

* _MPointer():_ constructor de la clase MPointer
* _~MPointer():_ destructor de la clase.
* _MPointer<T> static New():_método que sirve para crear un nuevo objeto MPointer.
* _void setID(int ID):_recibe un parámetro de tipo entero y toma ese valor para que sea el ID del objeto MPointer.
* _int getID():_retorna el valor del atributo ID del MPointer.
* _void set_dato(T dato)_:recibe un parámetro de tipo template y se lo asigna al atributo data.
* _int get_dato()_:devuelve el valor del atributo data.
* _T &(operator *()):_método para sobreescribir la función del operador &.
* _T operator &():_método para sobreescribir la función del operador &.
* _void operator =(MPointer<T>):_método para sobreescribir la función del operador =.
* _void operator =(T):_método para sobreescribir la función del operador =.
 
* **LinkedList**

Esta estructura es como su nombre lo indica una lista enlazada, la cual está compuesta por los siguientes atributos:

* _int size:_ representa el tamaño de la lista enlazada.
* _MPointer<T> *head:_ es un puntero que apunta al inicio de la lista enlazada.
