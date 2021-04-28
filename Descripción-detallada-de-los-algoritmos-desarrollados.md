Dentro de los algoritmos que se desarrollaron para el corrector funcionamiento del proyecto, se desarrollaron un gran variedad de estos: desde distintos filtros, como bucles e incluso hasta conversiones de tipos de datos. A continuación se presentaran solamente algunos de los muchos métodos que se generaron, esto debido a que no se desea sobresaturar de información a esta documentación.

* Como solicitar memoria en el servidor:

        if (this->InUse.exists(name, Memory::InUse.GetHead())){
            this->Rewrite(this->InUse.returnAddress(name, Memory::InUse.GetHead()), this->InUse.returnType(name, Memory::InUse.GetHead()), i);

        }else if (!this->InUse.exists(name, Memory::InUse.GetHead())){
            this->Using_Memory(type, i, name);
            std::cout<<"aqui 1"<<std::endl;
        }

El filtro que se muestra en la parte s