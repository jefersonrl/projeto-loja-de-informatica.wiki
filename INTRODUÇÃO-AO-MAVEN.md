# Instalando o maven
## http://mirror.nbtelecom.com.br/apache/maven/maven-3/3.5.2/binaries/apache-maven-3.5.2-bin.zip

## Descompacta
Eu descompactei aqui
D:\apache-maven-3.5.2

## Abre o  o settings.xml e ajuste conforme abaixo
Esse setting se encontra em D:\apache-maven-3.5.2\conf\settings.xml
`|-->`
`<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"`
          `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
          `xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">`
  `<!-- localRepository`
   `| The path to the local repository maven will use to store artifacts.`
   `|`
   `| Default: ${user.home}/.m2/repository`
  `<localRepository>/path/to/local/repo</localRepository>`
  `-->`
 `** <localRepository>D:\m2</localRepository>**`

## O maven é feito em java então seu java tem que estar funcionando
faça o teste da seguinte maneira:

`:\Users\Aluno_2>java -version`
`java version "1.8.0_73"`
`java(TM) SE Runtime Environment (build 1.8.0_73-b02)`
`java HotSpot(TM) 64-Bit Server VM (build 25.73-b02, mixed mode)`

## Agora configure o path pra habilitar o comando mvn
Lembra das aulas de GSOII?
Vamos entender junto o que significa isso...

Por enquanto o comando mvn do maven ainda não funciona sem configurar o path, vamor ver?

`C:\Users\Aluno_2>mvn -version`
'mvn' não é reconhecido como um comando interno
ou externo, um programa operável ou um arquivo em lotes.


Bom então vamos configurar...

`C:\Users\Aluno_2>mvn -version`
`Apache Maven 3.5.2 (138edd61fd100ec658bfa2d307c43b76940a5d7d; 2017-10-18T05:58:13-02:00)`
`Maven home: D:\apache-maven-3.5.2\bin\..`
`Java version: 1.8.0_73, vendor: Oracle Corporation`
`Java home: C:\Program Files\Java\jre1.8.0_73`
`Default locale: pt_BR, platform encoding: Cp1252`
`OS name: "windows 7", version: "6.1", arch: "amd64", family: "windows"`


Bom já que tá funcionando, vamos criar um projeto então...

## Criando um projeto hello world
mvn archetype:generate

O maven então vai fazer um monte de downloads e depois sugerir o archetypo mais básico, conforme abaixo
**Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): 1147:**
Claro que a gente aceita esse archetipo mais básico que é o 1147

A gente aceita também a última versão do archetypo
Choose org.apache.maven.archetypes:maven-archetype-quickstart version:
1: 1.0-alpha-1
2: 1.0-alpha-2
3: 1.0-alpha-3
4: 1.0-alpha-4
5: 1.0
6: 1.1
Choose a number: 6:

E então a gente escolhe o nosso groupid que **é a url ao contrário que representa a nossa organização**

Downloaded from central: https://repo.maven.apache.org/maven2/o
1.jar (6.2 kB at 20 kB/s)
Define value for property 'groupId': br.edu.eteczl

Depois o nome do projeto
Define value for property 'artifactId': **pc2helloworld**

E por fim a versão, que a gente vai usar essa mesma que o mvn está sugerindo...
Define value for property 'version' 1.0-SNAPSHOT: :


`Define value for property 'package' br.edu.eteczl: :`
`Confirm properties configuration:`
`groupId: br.edu.eteczl`
`artifactId: pc2helloworld`
`version: 1.0-SNAPSHOT`
`package: br.edu.eteczl`
 `Y: :`
`[INFO] ----------------------------------------------------------------------------`
`[INFO] Using following parameters for creating project from Old (1.x) Archetype: maven-archetype-quickstart:1.1`
`[INFO] ----------------------------------------------------------------------------`
`[INFO] Parameter: basedir, Value: C:\Users\Aluno_2`
`[INFO] Parameter: package, Value: br.edu.eteczl`
`[INFO] Parameter: groupId, Value: br.edu.eteczl`
`[INFO] Parameter: artifactId, Value: pc2helloworld`
`[INFO] Parameter: packageName, Value: br.edu.eteczl`
`[INFO] Parameter: version, Value: 1.0-SNAPSHOT`
`[INFO] project created from Old (1.x) Archetype in dir: C:\Users\Aluno_2\pc2helloworld`
`[INFO] ------------------------------------------------------------------------`
`[INFO] BUILD SUCCESS`
`[INFO] ------------------------------------------------------------------------`
`[INFO] Total time: 15:29 min`
`[INFO] Finished at: 2018-03-07T20:32:46-03:00`
`[INFO] Final Memory: 14M/146M`
`[INFO] ------------------------------------------------------------------------`

C:\Users\Aluno_2>

A saída acima indica que nosso projeto foi construído com sucesso, agora vamos dar uma olhada nele...

## Estrutura básica do projeto maven

vamos entrar na pasta do projeto

C:\Users\Aluno_2>cd pc2helloworld


C:\Users\Aluno_2\pc2helloworld>dir
 O volume na unidade C não tem nome.
 O Número de Série do Volume é 4E37-3DAA

 Pasta de C:\Users\Aluno_2\pc2helloworld

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32               786 pom.xml
07/03/2018  20:32    <DIR>          src
               1 arquivo(s)            786 bytes
               3 pasta(s)   368.787.288.064 bytes disponíveis


Vamos ver dentro de cada diretório

C:\Users\Aluno_2\pc2helloworld>dir /S
 O volume na unidade C não tem nome.
 O Número de Série do Volume é 4E37-3DAA

 Pasta de C:\Users\Aluno_2\pc2helloworld

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32               786 pom.xml
07/03/2018  20:32    <DIR>          src
               1 arquivo(s)            786 bytes

 Pasta de C:\Users\Aluno_2\pc2helloworld\src
Aqui dentro do diretório sources tem esse main e esse test, porque vcs acham que tem main e test?
07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32    <DIR>          main
07/03/2018  20:32    <DIR>          test
               0 arquivo(s)              0 bytes
É que dentro do main fica o código do projeto mesmo e dentro do tests fica os códigos de testes automatizados..


 Pasta de C:\Users\Aluno_2\pc2helloworld\src\main

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32    <DIR>          java
               0 arquivo(s)              0 bytes

 Pasta de C:\Users\Aluno_2\pc2helloworld\src\main\java

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32    <DIR>          br
               0 arquivo(s)              0 bytes

 Pasta de C:\Users\Aluno_2\pc2helloworld\src\main\java\br

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32    <DIR>          edu
               0 arquivo(s)              0 bytes

 Pasta de C:\Users\Aluno_2\pc2helloworld\src\main\java\br\edu

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32    <DIR>          eteczl
               0 arquivo(s)              0 bytes

 Pasta de C:\Users\Aluno_2\pc2helloworld\src\main\java\br\edu\eteczl

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32               189 App.java
               1 arquivo(s)            189 bytes

 Pasta de C:\Users\Aluno_2\pc2helloworld\src\test

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32    <DIR>          java
               0 arquivo(s)              0 bytes

 Pasta de C:\Users\Aluno_2\pc2helloworld\src\test\java

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32    <DIR>          br
               0 arquivo(s)              0 bytes

 Pasta de C:\Users\Aluno_2\pc2helloworld\src\test\java\br

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32    <DIR>          edu
               0 arquivo(s)              0 bytes

 Pasta de C:\Users\Aluno_2\pc2helloworld\src\test\java\br\edu

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32    <DIR>          eteczl
               0 arquivo(s)              0 bytes

 Pasta de C:\Users\Aluno_2\pc2helloworld\src\test\java\br\edu\eteczl

07/03/2018  20:32    <DIR>          .
07/03/2018  20:32    <DIR>          ..
07/03/2018  20:32               679 AppTest.java
               1 arquivo(s)            679 bytes

     Total de Arquivos na Lista:
               3 arquivo(s)          1.654 bytes
              35 pasta(s)   368.787.288.064 bytes disponíveis

C:\Users\Aluno_2\pc2helloworld>


