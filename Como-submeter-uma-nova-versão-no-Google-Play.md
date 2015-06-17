Neste tutorial será explicado como submeter uma nova versão do aplicativo nu3 no **Google Play**.

Os procedimentos seguidos para atualizar uma versão no Google Play é diferente de quando postamos o aplicativo pela primeira vez. Nas próximas vezes, o Google Play precisa reconhecer que seu aplicativo é a mesmo do publicado anteriormente através de sua **versionCode** e sua chave privada e **substituí-lo pela nova versão**. Para ocorrer esta identificação, todo aplicativo possui uma chave única **(keystore)** que funciona como uma assinatura digital. Esta chave é **secreta** e somente os integrantes do Projeto nu3 a tem (senão qualquer pessoa poderia submeter uma atualização). Para ter acesso a keystore, fale com um dos integrantes.

###Atualizando o código da versão

Para que o Google Play reconheça que a nova publicação do aplicativo se trata de uma atualização, é preciso alterar o **versionCode** no arquivo **config.xml** (na maior hierarquia de pasta) dentro da pasta do projeto.
O versionCode é um número inteiro que identifica o número da versão e deve ser sempre incrementado a cada atualização, ou seja, o Google Play não vai aceitar uma aplicação com o versionCode igual ou inferior da aplicação já publicada. A tag **version** dentro do arquivo **config.xml** serve apenas para nomear a versão que aparecerá para o usuário no Google Play. 


###Atualizando a chave da nova versão

Na pasta do aplicativo, mais especificamente do projeto android (.../plataform/android), criar um aquivo texto chamado **ant.properties**. Dentro deste arquivo *.properties*, diga aonde está localizado sua chave privada:
  
         key.store=/Users/username/Documents/path/to/nu3key.keystore
         key.alias=nu3

Sendo o **key.store** o caminho de onde está localizado a chave (a partir do drive C, no Windows) e o **key.alias** o nome da aplicação criado junto da chave privada (neste caso, é nu3).


Depois disso abra o prompt de comando, acesse a pasta do projeto e dê um **build** no projeto:

         phonegap build android

Assim que a execução terminar, verifique se na pasta (.../platforms/android/bin) foram criados os seguintes 5 arquivos:

        NOME_DO_APLICATIVO.ap_
        NOME_DO_APLICATIVO.ap_.d
        NOME_DO_APLICATIVO-debug.apk
        NOME_DO_APLICATIVO-debug-unaligned.apk
        NOME_DO_APLICATIVO-debug-unaligned.apk.d

###Versão Debug vs. Versão Release

Versão Debug é a versão de testes, que é constantemente alterada pelos desenvolvedores enquanto a Versão Release é a versão final, que será acessada pelo usuário no Google Play. O Google Play aceita apenas a versão release (do usuário), portanto, é necessário transformar a versão debug em release. Perceba que todos os arquivos gerados anteriormente são de *debug*.

###Gerando .apk para release

Acesse novamente o diretório do android e execute o comando **ant release**:

        cd platforms/android
        ant release

Provavelmente nesta etapa será requisitada a senha da nossa **keystore** e de nosso alias **nu3**.
Insira a mesma senha para ambos.

Verifique agora que na pasta platforms/android/bin temos versões release de nosso app:

        AppName-release.apk 
        AppName-release-unaligned.apk 
        AppName-release-unsigned.apk 
        AppName-release-unsigned.apk.d


Agora, acesse a pasta /bin através do prompt e execute os seguintes comandos **jarsigner**:

        cd bin
        jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore /Users/username/Documents/path/to/nu3key.keystore AppName-release-unsigned.apk nu3

Insira novamente a senha da chave.

Agora, verifique o release app para verificar se ele foi assinado corretamente:

        jarsigner -verify -verbose -certs AppName-release-unsigned.apk

Então, basta executar um **zipalign** para gerar o .apk final:

        zipalign -v 4 AppName-release-unsigned.apk AppName.apk

Aparecerá uma mensagem de **"Verification successful"**, e agora, basta submeter ao Google Play através do dashboard de desenvolvedor.

###Google Play

Vamos agora apenas conhecer o site em que as novas versões serão publicadas.

Entre no site do [Desenvolvedor](https://play.google.com/apps/publish) da Google Play. O site pedirá um usuário e uma senha. Peça estes dados a um dos integrantes do Projeto.