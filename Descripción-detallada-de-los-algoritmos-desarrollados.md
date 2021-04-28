Dentro de los algoritmos que se desarrollaron para el correcto funcionamiento del proyecto, se desarrollaron un gran variedad de estos: desde distintos filtros, como bucles e incluso hasta conversiones de tipos de datos. A continuación se presentaran solamente algunos de los muchos métodos que se generaron, esto debido a que no se desea sobresaturar de información a esta documentación.

* Como solicitar memoria en el servidor:

        if (this->InUse.exists(name, Memory::InUse.GetHead())){
            this->Rewrite(this->InUse.returnAddress(name, Memory::InUse.GetHead()), this->InUse.returnType(name, Memory::InUse.GetHead()), i);

        }else if (!this->InUse.exists(name, Memory::InUse.GetHead())){
            this->Using_Memory(type, i, name);
            std::cout<<"aqui 1"<<std::endl;
        }

El filtro que se muestra en la parte superior o es una porción del método que se encarga de realizar las verificaciones para reconocer de que manera la memoria deberá de ser manipulada; es decir, si esta variable deberá de tomar el espacio que otra dejo, si debe de generar un espacio en memoria completamente nuevo o si deberá de sobreescribir una ya existente. 

En este caso, se muestra como el código verifica si la variable que se desea agregar ya existe, y de ser así, esta será sobreescrita. De lo contrario, estos datos pasarían a otra función que verificaría si la memoria que debe de usarse sería una de reciclaje o una completamente nueva.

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

Nuevamente, en el código que se muestra en el cuadro superior, se ve uno de los métodos más utilizados por parte del servidor para hacer los envíos al cliente con la información que se obtuvo al realizar la asignación de memoria. Este viene a ser un método estático que forma parte de la clase Parser. Su función es muy sencilla, este se encuentra a cargo de generar un QJsonDocument que contiene toda la información que debe ser reenviada al cliente. Cuando este genera el documento, pasará por otros métodos de Parser los cuales trabajar su tipo de dato y lo convertirán a aquel que sea necesitado para el fin que se necesita.

* Cómo se lee el código

``

    QStringList lines = code.split("\n");
    lines.removeAll("");


    for (int i = 0; i < lines.size(); i++) {
        words.append(lines[i].split(" "));
        words[i].removeAll("");
    }

En este código se muestra un fragmento de uno de los principales códigos del Interpreter, este se encargar de subdividir el código ingresado en una QStringList, el punto en el que se dividen las listas es al ingresar un salto de línea, por lo que cada una de esos QString representan una línea de código, por lo que luego se le vuelve a aplicar el mismo procedimiento a cada uno de esos QString y las QStringList resultantes se almacenan en una QList, luego se realizan diferentes comprobaciones y se eliminan los QString que se encuentren vacíos, ya que estos no aportan al funcionamiento del código.

* Cómo se interpreta el código


``


    QString type = words[line][0];
    QString label = words[line][1];
    QString Value = words[line][3];
    doc.setObject(Parser::CreateJsonObj_NoAddress(type.toStdString(), label.toStdString(), Value.toStdString()));
    std::string Json= Parser::ReturnChar(doc); //String to char                  
    stringMainWindow::setJson(Json);


Este segmento de código muestra la declaración de una variable luego de que el Interpreter realice la comprobaciones necesarias para determinar si es posible instanciar la variable escrita en el código, en este se muestra que se le pasan valores en forma de string a un QJsonDocument que luego se es convertido mediante el Parser a un string, por último le envía este valor a MainWindow y a su vez, esta lo envía al servidor mediante el cliente 

