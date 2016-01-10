## dpm ##
### Pré-instalação do data package

Em Linux (testado em Ubuntu 15.10, em que qualquer distribuição de *buntu terá código semelhante mas em Mac e Windows poderá ser diferente), antes de correr este código, convém instalar o pacote de NodeJs que permite a instalação do datapackage. 
Portanto, se `sudo npm` devolver `sudo: npm: command not found`, correr primeiro `sudo apt-get install nodejs npm`

### Instalação do Data Package

    `sudo npm install -g datapackage
    
    mkdir a-nossa-data-package
    cd a-nossa-data-package
    touch data.csv
    dpm init

    dpm validate`
    