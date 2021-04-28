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