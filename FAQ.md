O que é?
--------

A Central de Dados é um portal independente onde são disponibilizados vários
datasets em bruto relativos a informação pública de todo o género, desde
a escala nacional até à local. Toda essa informação, que normalmente encontramos
em sites e formatos diferentes, é colocada à disposição segundo os princípios de
_open data_: formatos abertos e acesso livre, gratuito e sem restrições.

A Central de Dados é um esforço do [Transparência Hackday Portugal](http://transparenciahackday.org) com o apoio da
[Journalism++](http://jplusplus.org), e deve a sua existência ao trabalho da [Open Knowledge](http://okfn.org)
em formatos abertos para publicação de datasets.


O que é um dataset?
-------------------

(Para quem sabe, mais abaixo estão explicadas questões mais técnicas sobre a
Central.)


Para que serve ter datasets?
----------------------------


Em que formato estão disponíveis os dados?
------------------------------------------

Os datasets que disponibilizamos são publicados em CSV, seguindo a norma Tabular
Data Package. Podem ser abertos em qualquer editor de texto, mas são melhor
visualizados num editor de folhas de cálculo como o LibreOffice Calc, Google
Spreadsheets ou Microsoft Excel.

Contamos num futuro próximo alargar as opções a outros formatos livres como JSON
e OpenDocument.


Porque é importante o acesso aos dados em bruto?
------------------------------------------------

Um dataset em bruto é...

Quanto maior o nível de granularidade, melhor: fornecer resultados eleitorais ao
nível da freguesia permite utilizações bem mais amplas do que um dataset apenas
com os resultados nacionais.


Mas já existe o dados.gov.pt e o Pordata, não é?
------------------------------------------------

O dados.gov.pt é um recurso fantástico ao qual recorremos frequentemente. A
Central de Dados não procura ser uma alternativa, mas sim um complemento ao
dados.gov.pt, contribuindo para um ecossistema de informação pública disponível
livremente em formatos abertos.


Quem está por trás do projeto?
------------------------------

A Central de Dados foi construída para lidar com alguns dos desafios que
surgiram ao longo dos 5 anos de atividade do Transparência Hackday Portugal. 

A Ana Isabel Carvalho e o Ricardo Lafuente trataram do motor que alimenta a
Central, bem como o logo e o design do site. A curadoria dos datasets é assegurada por ambos.

A edição dos datasets 

Qual é o software que sustenta este site?
-----------------------------------------

100% software livre e aberto!

O motor deste site chama-se [Datacentral](https://github.com/centraldedados/datacentral) e foi desenvolvido especificamente para
construir a Central de Dados. É um conjunto de scripts Python que operam sobre
data packages alojadas em repositórios Git para construir um site estático, que
pode ser colocado em qualquer webserver e atualizado com cron jobs simples.

O formato data package foi desenvolvido pela Open Knowledge Foundation e
representa uma excelente solução para o desafio de publicar datasets em bruto. O
sistema de controlo de versões Git é perfeito para permitir a difusão e
colaboração no melhoramento de código e datasets.

Todo o código Python, HTML e CSS foi escrito usando os editores Gedit e Vim em
portáteis a correr Debian Linux. O servidor que aloja o site corre o webserver
Apache. O logo e elementos gráficos foram desenhados em papel, Gimp e Inkscape.

O código-fonte deste site é software livre e está disponível segundo os termos
copyleft da GNU General Public License.


Como posso contribuir?
----------------------

Há muitas formas de ajudar a tornar a Central de Dados um recurso melhor!

* Para quem gosta de usar Python para falar com os computadores, aceitamos todo
  o tipo de contributos no código do site! O software que faz mexer a Central é
  o datacentral e o seu repositório vive no GitHub. Aceitamos pull requests e
  quaisquer sugestões e bugs no issue tracker.

* Para quem pode dar uma mão a limpar CSV's e corrigir metadados, as várias
  fontes de dados precisam de quem as mantenha! Temos vários datasets, alguns
  deles ainda a precisar de algum trabalho, que podem ser "adotados" por quem
  quiser ajudar ao esforço de manter os dados fiéis e atuais. É só contactar-nos
  e tratamos de explicar todo o processo -- é simples e até divertido.

* Para quem gosta de dados e de fazer coisas bonitas com eles, convidamos todas
  as pessoas interessadas a usá-los em visualizações, análises e outras
  aplicações criativas. Pedimos a gentil inclusão da Central de Dados como fonte
  de dados, e temos todo o gosto em ajudar a divulgar os vários exemplos do que
  é possível fazer com dados.



-----

Notas para integrar no FAQ
==========================

- No standard for data distribution
- Many entities publish in manifold ways
- how to publish consistently?

- em PT precisamos de bulk data
- data packaging - outro elemento na pipeline
- OKFN

- onde encaixa a geração? Descentralização?
- replicação sem config
- o repositório de informação pública com curadoria em PT
- adesão ao modelo de data packages

Public data distribution

0. We've been working on a indpendent portal for bulk public data distribution
1. Interfaces in citizen portals (rever princípios)
2. Problema no Demo.cratica -- dados heterogéneos
3. Standard pra distribuição? Pipeline
  - dataset creation
  - dataset distribution
  - dataset reuse
4. Existing stuff: local data.gov sites (dados.gov.pt)

4. Inspiration: CKAN, Data package format
5. Open data distribution portals -- interface (front and back end)
6. Git as backend
7. Local replication should be easy, the whole thing should fit on a zip file/USB stick (workshops, decentralization, easy deployment on institutions)
