# Introdução ao formato

Cada data package tem os seguintes elementos:

  * O diretório `data/`, que contém um ou mais ficheiros CSV
  * O ficheiro `datapackage.json`, que descreve todos os meta-dados da data package em formato JSON
  * O ficheiro `README.md`, em formato Markdown, com informação para seres
    humanos sobre as fontes de informação, limitações do conteúdo e outros
    pormenores relevantes.

## Data packages vs. Tabular Data Packages

# Metadados

Toda a informação da data package é integrada no ficheiro `datapackage.json`. Este ficheiro pode ser automaticamente criado com o comando `dpm init`, mas deve ser cuidadosamente revisto para assegurar que não falta nada.

## Campos

Segue-se uma explicação dos campos que importa preencher, juntamente com
exemplos do que colocar em cada um.

  * `name`:
    * Exemplo: `parlamento-registos_interesses`
  * `title`:
    * Exemplo: `Registos de interesses dos deputados`
  * `description`
    * Exemplo: `Registos de interesses dos deputados da AR desde 2005`
  * `homepage`: URL da Central de Dados para esta data package
    * Exemplo: `http://centraldedados.pt/datasets/parlamento-registos_interesses`
  * `version`:
    * Exemplo: `0.2.0`
  * `repository`: URL onde pode ser encontrado o repositório git da data package.
    * Exemplo: `git://....`
  * `sources`: Lista de uma ou mais fontes de informação. Ver abaixo para o formato.
  * `license`:
    * Open Database License: `OdBL`
    * Public Domain Database License: `PDDL`
  * `resources`: Detalhes sobre os ficheiros de dados incluídos. Ver abaixo
    para o formato.

Resources:

  * `name`:
  * `path`:
  * `format`:
  * `mediatype`:
  * `bytes`:
  * `schema`: `fields` -> `name`, `type`, `description`

Sources: