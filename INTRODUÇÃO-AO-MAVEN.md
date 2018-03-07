# Instalando o maven
## http://mirror.nbtelecom.com.br/apache/maven/maven-3/3.5.2/binaries/apache-maven-3.5.2-bin.zip

## Descompacta
Eu descompactei aqui
D:\apache-maven-3.5.2

## Abre o  o settings.xml e ajuste conforme abaixo
Esse setting se encontra em D:\apache-maven-3.5.2\conf\settings.xml
|-->
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <!-- localRepository
   | The path to the local repository maven will use to store artifacts.
   |
   | Default: ${user.home}/.m2/repository
  <localRepository>/path/to/local/repo</localRepository>
  -->
 ** <localRepository>D:\m2</localRepository>**

## O maven é feito em java então seu java tem que estar funcionando
faça o teste da seguinte maneira:

:\Users\Aluno_2>java -version
java version "1.8.0_73"
java(TM) SE Runtime Environment (build 1.8.0_73-b02)
java HotSpot(TM) 64-Bit Server VM (build 25.73-b02, mixed mode)

## Agora configure o path pra habilitar o comando mvn
Lembra das aulas de GSOII?
Vamos entender junto o que significa isso...

Por enquanto o comando mvn do maven ainda não funciona sem configurar o path, vamor ver?

C:\Users\Aluno_2>mvn -version
'mvn' não é reconhecido como um comando interno
ou externo, um programa operável ou um arquivo em lotes.

C:\Users\Aluno_2>

Bom então vamos configurar...

C:\Users\Aluno_2>mvn -version
Apache Maven 3.5.2 (138edd61fd100ec658bfa2d307c43b76940a5d7d; 2017-10-18T05:58:13-02:00)
Maven home: D:\apache-maven-3.5.2\bin\..
Java version: 1.8.0_73, vendor: Oracle Corporation
Java home: C:\Program Files\Java\jre1.8.0_73
Default locale: pt_BR, platform encoding: Cp1252
OS name: "windows 7", version: "6.1", arch: "amd64", family: "windows"




