Welcome to the openbts-biller wiki!

The wiki is only in Portuguese for now but a future version in English is planned.

Para ver o manual de instalação do CELCOMBiller aperte [aqui](https://docs.google.com/document/d/1mYQn89K7JwXHz5MfORVF36PgqTYvR4phQUfBoFc2ItM/edit?usp=sharing) 

Para ver o manual de uso do CELCOMBiller aperte [aqui](https://docs.google.com/document/d/1ENqupGNr4sEumT2YEv1U0FkJt7xOhkwbWucH3NoC0Qw/edit?usp=sharing)

Para ver o manual do desenvolvedor do CELCOMBiller aperte [aqui](https://docs.google.com/document/d/11D9Pk86Xuaq6gn2b5A1oAPM0pjXtoMgW12KDatlkIjw/edit?usp=sharing)


O OpenBTS é um programa criado pelo Range Networks que junto com uma USRP ( Universal Software Radio Peripheral ) cria uma rede de telefonia de segunda geração completamente funcional, porém nesta rede não existe atualmente um método de controlar o acesso do usuário a conexão de dados GPRS. Neste contexto foi proposto a modificação do código fonte do OpenBTS para possibilitar o monitoramento do acesso a dados.

Para fazer modificações no sistema é aconselhado que se siga as regras definidas pela Range Networs, tal regras estão escritas no arquivo doc/CodingStand.

Para fazer modificações no OpenBTS é necessário o conhecimento em:

* C++ 
* OpenBTS
* GSM
* GPRS
* JSON
* HTTP
* cURL
* [cURLpp](http://www.curlpp.org)
* [JSONCpp](https://github.com/open-source-parsers/jsoncpp)


O “plugin” do OpenBTS basicamente monitora o OpenBTS e sempre que um pacote de dados for recebido ou transferido uma requisição HTTP é enviada para o back-end para que o tamanho, em bytes, do pacote transferido seja descontado o usuário que recebeu e/ou envidou o pacote.

A “magica” do sistema esta na função to_celcom_biller no arquivo SGSNGGSN/Sgsn.cpp que é chamada sempre que um novo pacote é transferido. Para fazer a requisição para o back-end é necessário informar o tamanho do pacote e o IMSI do usuário, porém o pacote possui apenas o IP do usuário.

O cruzamento das informaçoes de IP e IMSI é feito na função to_celcom_biller que percorre a lista sGmmInfoList, que é uma lista da estrutura GmmInfo, verificando qual dos Gmm possui um IP associado igual ao IP do pacote, quando o contexto Gmm certo é achado o valor do IMSI é extraido e então o sistema checa se o usuário possui ou não créditos para dados ( através da função has_credit), caso o usuário possua créditos o pacote é transferido e o sistema faz a requisição para o back-end para reduzir o saldo so usuário, caso o usuário não possua créditos o contexto Gmm do usuário é apagado.

Atualmente o sistema utiliza cURLpp  para fazer os requests e JSONCpp para editar os JSONs.


