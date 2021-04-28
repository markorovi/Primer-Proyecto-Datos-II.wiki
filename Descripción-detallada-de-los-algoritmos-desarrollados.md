Dentro de los algoritmos que se desarrollaron para el corrector funcionamiento del proyecto, se desarrollaron un gran variedad de estos: desde distintos filtros, como bucles e incluso hasta conversiones de tipos de datos. A continuación se presentaran solamente algunos de los muchos métodos que se generaron, esto debido a que no se desea sobresaturar de información a esta documentación.

* Como solicitar memoria en el servidor:

`void Memory::Need_Memory(std::string type, std::string i, std::string name) {
    if (this->to_recicle.empty()){
        if (this->InUse.exists(name, Memory::InUse.GetHead())){
            this->Rewrite(this->InUse.returnAddress(name, Memory::InUse.GetHead()), this->InUse.returnType(name, Memory::InUse.GetHead()), i);

        }else if (!this->InUse.exists(name, Memory::InUse.GetHead())){
            this->Using_Memory(type, i, name);
            std::cout<<"aqui 1"<<std::endl;
        }
    } else{
        bool flag = false;
        for (std::vector<int>::iterator it = this->to_recicle.begin(); it != this->to_recicle.end(); ++it){
            int closest = this->InUse.return_listPostion(this->InUse.GetHead(), *it);
            std::cout << closest<< "--"<<std::endl;
            if (closest != NULL){
                std::cout<<type;
                if (type == "int" and closest >= 4){
                    this->Reciclying_Memory(type, i, closest-4, name);
                    this->to_recicle.erase(it);
                    flag = true;
                    break;
                } else if (type=="char" and closest >= 1){`...