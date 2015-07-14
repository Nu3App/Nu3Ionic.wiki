Neste tutorial será explicado como submeter uma nova versão do aplicativo nu3 no **Google Play**.



Os procedimentos seguidos para atualizar uma versão no Google Play é diferente de quando postamos o aplicativo pela primeira vez. Nas próximas vezes, o Google Play precisa reconhecer que seu aplicativo é a mesmo do publicado anteriormente através de sua **versionCode** e sua chave privada e **substituí-lo pela nova versão**. Para ocorrer esta identificação, todo aplicativo possui uma chave única **(keystore)** que funciona como uma assinatura digital. Esta chave é **secreta** e somente os integrantes do Projeto nu3 a tem (senão qualquer pessoa poderia submeter uma atualização). Para ter acesso a keystore, fale com um dos integrantes.

###Atualizando o código da versão

Para que o Google Play reconheça que a nova publicação do aplicativo se trata de uma atualização, é preciso alterar o **versionCode** no arquivo **config.xml** (na maior hierarquia de pasta) dentro da pasta do projeto.
O versionCode é um número inteiro que identifica o número da versão e deve ser sempre incrementado a cada atualização, ou seja, o Google Play não vai aceitar uma aplicação com o versionCode igual ou inferior da aplicação já publicada. A tag **version** dentro do arquivo **config.xml** serve apenas para nomear a versão que aparecerá para o usuário no Google Play. 

## NOVO! 
Caso você já possua o arquivo de keystore pule para a etapa do **Crosswalk Publishing**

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

## Crosswalk Publishing

Com Crosswalk o processo de publicação é mais simplificado e requer menos passos. Para publicar você irá necessitar do arquivo que contem a keystore da aplicação e as senhas referentes ao Key.Alias e Key.Store. 

* Primeiramente entre na pasta do Android em "platforms/android".
* Crie o arquivo "release-signing.properties"
* Dentro do arquivo insira as seguintes linhas e informações sem as "":

        key.store="/caminho_para/nu3key.keystore"
        key.store.password="senha do key.store"
        key.alias="nu3"
        key.alias.password="senha do key.alias"

* Mude o número da versão no arquivo **config.xml** na pasta raiz.
* No prompt de comando, dentro da pasta raiz do projeto Nu3, faça o build da aplicação usando o comando: **ionic build --release**
* Pronto, ele ira gerar dois APKs já preparados para produção sem necessitar dos passos adicionais descritos anteriormente. Os apks são gerados em **\platforms\android\build\outputs\apk** com o nome **android-armv7-release.apk** e **android-x86-release.apk**. Agora é só fazer o upload tanto da versão armv7 e x86 no site do Desenvolvedor (o Google Play irá listar os dois apks em produção e irá submeter a versão correta para os usuários dependendo de suas plataformas).
* OBS. Lembre-se de deletar a pasta da plataforma no repositório git, listando-a no arquivo GitIgnore. (Não queremos que esses arquivos fiquem disponíveis no repositório).

###Google Play

Vamos agora apenas conhecer o site em que as novas versões serão publicadas.

Entre no site do [Desenvolvedor](https://play.google.com/apps/publish) da Google Play. O site pedirá um usuário e uma senha. Peça estes dados a um dos integrantes do Projeto.