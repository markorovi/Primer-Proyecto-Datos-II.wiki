Dentro de los algoritmos que se desarrollaron para el corrector funcionamiento del proyecto, se desarrollaron un gran variedad de estos: desde distintos filtros, como bucles e incluso hasta conversiones de tipos de datos. A continuación se presentaran solamente algunos de los muchos métodos que se generaron, esto debido a que no se desea sobresaturar de información a esta documentación.

* Como solicitar memoria en el servidor:

        if (this->InUse.exists(name, Memory::InUse.GetHead())){
            this->Rewrite(this->InUse.returnAddress(name, Memory::InUse.GetHead()), this->InUse.returnType(name, Memory::InUse.GetHead()), i);

        }else if (!this->InUse.exists(name, Memory::InUse.GetHead())){
            this->Using_Memory(type, i, name);
            std::cout<<"aqui 1"<<std::endl;
        }

El filtro que se muestra en la parte superioro es una porción del método que se encarga de realizar las verificaciones para reconocer de que manera la memoria debera de ser manipulada; es decir, si esta variable debera de tomar el espacio que otra dejo, si debe de generar un espacio en memoria completamente nuevo o si deberá de sobreescribir una ya existente. 

En este caso, se muestra como el codigo verifica si la variable que se desea agregar ya existe, y de ser así, esta será sobreescrita. De lo contrario, estos datos pasarían a otra funcion que verificaría si la memoria que debe de usarse sería una de reciclaje o una completamente nueva.

* Como generar y descomprimir los archivos Json que son enviados por medio de los sockets


``

    QJsonObject Parser::CreateJsonObj_Address(std::string type, std::string name, std::string value, std::string address){

        QJsonObject obj;
        obj["type"] = type.c_str();
        obj["name"] = name.c_str();
        obj["value"] = value.c_str();
        obj["address"] = address.c_str();
        return obj;
    }

Nuevamente, en el código que se muestra en el cuadro superior, se ve uno de los métodos más utilizados por parte del servidor para hacer los envíos al cliente con la información que se obtuvo al realizar la asignación de memoria. Este viene a ser un método estático que forma parte de la clase Parser. Su funcíon es muy sencilla, este esta acargo de generar un QJsonDocument que contiene toda la información que debe ser reenviada al cliente. Cuando este genera el documento, este pasará por otros métodos de Parser los cuales trabajar su tipo de dato y lo convertiran a aquel que sea necesitado para el fin que se necesita.



