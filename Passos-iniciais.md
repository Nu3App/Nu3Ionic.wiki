Bem vindo ao Projeto nu3!

Por meio deste texto, será explicado quais os primeiros passos que você deve dar para iniciar o Projeto nu3 conosco. É necessário instalar alguns programas, por exemplo.

###GitHub

Crie uma conta no [GitHub](https://github.com/). É por aqui que os integrantes trocam e atualizam as informações sobre os códigos do projeto. Ele será útil quando você estiver programando.

Instale também o [Git](http://git-scm.com/). Se você estiver operando o Linux, abra o terminal e digite **sudo apt-get install git** e dê enter.

###Laboratório Sidad

Nosso laboratório na Unifesp localiza-se no térreo, ao lado da biblioteca (Lab 02). Há computadores disponíveis no local para que você possa desenvolver o projeto. Se preferir, você pode utilizar seu próprio computador portátil.

Seria interessante que você aprimorasse seus conhecimentos sobre Linux, pois todas as máquinas (computadores) do Lab estão configuradas para Linux. Os procedimentos para instalar um programa no Linux é diferente de quando instalamos o mesmo programa no Windows, por exemplo. Porém, tome muito cuidado ao manipular as variáveis do sistema!


###Java

Abra o Terminal (Linux) ou o Prompt de Comando (Windows) e verifique se o Java está instalado.
* Digite **java -version** e dê enter

Caso não esteja instalado, acesse o site do [Java](https://www.java.com) e instale-o. Se você estiver usando o Linux, leia as [instruções](https://www.java.com/pt_BR/download/help/linux_x64_install.xml) primeiramente. (Obs: verifique se as instruções se aplicam a sua plataforma. Se não, no mesmo site em que entrou, há links que o redirecionarão para outros tutoriais.)

###Phonegap / Apache Cordova

[Phonegap](http://phonegap.com) e Cordova são duas plataformas distintas que têm a mesma função de auxiliar no desenvolvimento de Aplicativos Web para Mobiles. Ou seja, na hora da instalação, você pode optar por um ou outro. Neste tutorial, optou-se pelo [Cordova](https://cordova.apache.org).

Pasos para a instalação do Cordova:

1. Instalar **NodeJS** (biblioteca):  entre [neste tutorial](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager) e procure qual a versão do seu Sistema Operacional (Windows, tipo do Linux...) e siga os passos de instalação. Caso ele peça para que você rode algo em "*root*", basta escrever a palavra **sudo** no terminal, antes do comando.
2. Para ver se a instalação foi efetivada, invoque o comando **node** e **npm**.
3. Instalar **Ant** (compilador): digite **sudo apt-get -u install ant**.
4. Por fim, instalar o **Cordova**: digite **sudo npm install -g cordova** no terminal.


###Eclipse

O [Eclipse](https://eclipse.org/) é um programa auxiliar que facilita a detecção de erros no seu código (via logcat).

Alguns programadores preferem trabalhar com o [Android Studio](http://developer.android.com/sdk/index.html), que possui a mesma função do Eclipse. Caso opte por este, baixe a versão *All Android Studio Packages*, de acordo com o seu Sistema Operacional (Windows, Linux...)

* Para os usuários do Windows: é necessário setar as variáveis do sistema para o Android (PATH)

### Primeiro projeto teste:
* Siga os passos do Getting Started do Android:
http://developer.android.com/training/basics/firstapp/creating-project.html
* Siga os passos do Getting Started do Phonegap/Cordova:
http://docs.phonegap.com/en/1.9.0/guide_getting-started_android_index.md.html  