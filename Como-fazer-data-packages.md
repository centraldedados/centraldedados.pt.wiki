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


### Problemas de instalação com Ubuntu
#### Em Ubuntu 15.10

A pré-instalação poderá causar conflitos com o NodeJS. Como tal, havendo problemas em correr os códigos `dpm init` e `dpm validate`, devolvendo erros tipo `/usr/bin/env: node: No such file or directory`, é necessário correr o seguinte código no terminal para ele fazer a associação aos ficheiros certos:

`sudo ln -s /usr/bin/nodejs /usr/bin/node`
(Ele poderá pedir a password se for o primeiro código que corre com `sudo`).

Reporte qualquer problema que surja com esta validação.

### dpm troubleshooting
#### DataPackage.json is Invalid

    