Para la realización de este proyecto, solamente se implemento una estructura de datos; la lista enlazada.

El motivo del por qué no se desarrollaron otras estructuras viene a ser que, al momento de la planificación del como se solucionaría el problema, no se visualizo la necesidad de la utilización de ninguna otra estructura de datos además de la lista enlazada.

* Lista enlazada

La funcionalidad de la lista enlazada que se encuentra presente dentro del proyecto viene a ser la de llevar y almacenar la información de las variables que se encuentran en memoria; es decir, datos como la dirección de memoria, el tipo de dato que se almacena en este, entre otros, son la información que se encuentra dentro de la lista.


``


    bool Linked_List::exists(std::string name, Node *head) {
        bool flag = false;
        if (this->lenght() > 0){
            for ( ; head; head = head->GetNext()){
                if (head->GetName() == name){
                    flag = true;
                }
            }
        }
        return flag;
    }


Por ejemplo, el método que se encuentra en la parte superior es uno de los más utilizados a lo largo del proyecto, más específicamente en lo relacionado a la manipulación de la memoria. Este metodo se encarga de recorrer la lista y verificar si una variable se encuentra en memoria; es decir, verifica si esta está declarada o no. Gracias a este método, es posible decidir cuando nuevas variables deber de ser sobreescritas o no.


``



    void * Linked_List::returnAddress(std::string name, Node *head) {
        if (this->lenght() > 0){
            for ( ; head; head = head->GetNext()){
                if (head->GetName() == name){
                    return head->GetAddress();
                }
            }
        }
    }

Nuevamente se puede ejemplificar la funcionalidad de esta lista con el método anterior. Gracias a este, es posible obtener la dirección de memoria especifica, basandose simplemente en que se conoce el nombre de la variable. Esto permite solucionar problemas com el sobreescribir variables de manera correcta.