# Tabela de Conteúdo
1. [Criando e gerenciando containers](#Criando-e-gerenciando-containers)
2. [Container](#Container)
3. [Docker Hub](#Docker-Hub)
4. [Fluxo da criação de containers](#Fluxo-da-criação-de-containers)
5. [Acessando um Container Ativo](#Acessando-um-Container-Ativo)
6. [Mapeando Port Container](#Mapeando-Port-Container)
7. [Entendendo e criando imagens Docker](#Entendendo-e-criando-imagens-Docker)
8. [Persistência Dados em Container Docker](#Persistência-Dados-em-Container-Docker)
9. [Conhecendo as Redes do Docker](#Conhecendo-as-Redes-do-Docker)
10. [Exemplo de Comunicação entre Dois Containers](#Exemplo-de-Comunicação-entre-Dois-Containers)
11. [Automatizando com o Docker Compose](#Automatizando-com-o-Docker-Compose)



# Criando e gerenciando containers

O **Docker** é uma plataforma open source que facilita a criação e administração de ambientes isolados. Ele possibilita o empacotamento de uma aplicação ou ambiente dentro de um container, se tornando portátil para qualquer outro host que contenha o **Docker** instalado.

### O que iremos ver nesse Lab:

* Instalação e configuração do Docker (README);
* Entender os Containers e suas camadas;
* Conhecer os principais comandos Docker; 
* O que é um container
* Como ele é diferente de uma máquina virtual
* Quais são as características e peculiaridades de um container
* Como ele vai funcionar.
* Como interagir os containers entre si
* Como podemos criar os nossos próprios containers
* Usar containers de terceiros 
* Como identificar se um container é original ou não, a nível de reconhecimento da comunidade.

# Container

É um espaço isolado dentro de um servidor, destinado à execução de aplicativos distribuídos, que permite rodar múltiplos sistemas separados em um único sistema operacional isoladamente.
A base dos containers são as imagens, que são as representações estáticas dos aplicativos ou dos serviços com suas configurações e dependências.

### Como os containers funcionam?
* O container é um processo dentro do sistema operacional;
* Utilizam os recursos do sistema operacional do host (o SO e demais recursos da máquina host é compartilhado como todos os containers); 
* São isolados, para um container ele é uma máquina física com todos os recursos necessário somente para ele;
* Em comparação a outros mecanismos de virtualização (por exemplo maquinas virtuais que utiliza hypervisor), a carga para execução é menor porque são processos, e não uma virtualização completa;
* Utiliza o conceito imagem, onde as imagens são compostas por camadas.
* As camadas das imagens são reaproveitadas, reduzindo o tamanho de armazenamento na máquina host.

### Isolamento dos containers
O isolamento é feito pelos chamados NAMESPACES que são quem garante o isolamento (rede, armazenagem, processamento, etc..) dos containers a nível de processo na nossa máquina host. Dessa forma os processos de um container ficaram isolado de todos os outros da nossa máquina host.

### Os NAMESPACES são divididos em 4 tipos (NET, IPC, MNT e UTS):
* NET: é o namespace de rede, que vai garantir o isolamento entre uma interface de rede de cada um dos containers e também do nosso sistema operacional original;
* IPC: é o namespace que vai ser de intercomunicação entre cada um dos processos da nossa máquina;
* MNT: é o namespace da parte de files system, sistema de arquivos, montagem, volumes e afins que também estão isolados;
* UTS: é o namespace responsável pelo compartilhamento, isolamento do host do nosso Kernel da máquina que está escutando o container. O UTS quem é responsável por digamos assim, reservar um pedaço do Kernel do sistema do host devidamente isolado para o container.

### Recursos dos containers
Para gerenciar os recursos físicos que são compartilhados entre esses processos existe o [Cgroups]. Ele fornece ao Docker o poder de compartilhar CPU, memória, I/O, etc., entre o host e o container. Além disso, é possível limitar ou restringir esses recursos para containers específicos.

Então graças aos namespaces e aos Cgroups nós conseguimos garantir isolamento, conseguimos garantir que nosso container funcione sem instalar um sistema operacional dentro dele, e também conseguiremos ter um controle de gerenciamento de recursos, como memória de CPU.

### Alguns comando importantes

* docker run: Usado para criar um container;
* docker stop: Usado par a parar um container. Recebi o ```ID``` ou ```name``` do container com parâmetro;
* docker start: Usado para iniciar um container que esteja parado. Recebi o ```ID``` ou ```name``` do container como parâmetro;
* docker ps: Lista os containers ativos;
* docker ps -a: Lista todos os containers (ativos e não ativos);
* docker exec -it: Usado para executar um comando dentro do container, onde a flag ```-it``` o ```i``` quis que é em modo interativo e o ```t``` para usar o terminal padrão do container;
* docker pause: Usado para pausar um container;
* docker unpause: Usado para ativar container que esteja com o status ```PAUSED```;
* docker --help: Lista todos os comandos do docker;
* docker rm: Usado para remover um container.  Recebi o ```ID``` ou ```name``` do container como parâmetro;


# Docker Hub

[Docker Hub] é um serviço de repositório fornecido pelo Docker para localizar e compartilhar imagens de contêiner.

Quando executamos o comando ```Docker run``` o docker tenta buscar a imagem no repositório local, e caso não encontre, tenta buscar no repositório remoto que no caso é o Docker Hub.
 
Veja no exemplo onde o docker não encontrou a imagem no repositório local:
```sh
   docker run hello-world
```
```sh
   Unable to find image 'hello-world:latest' locally
   latest: Pulling from library/hello-world
   2db29710123e: Pull complete
   Digest: sha256:c77be1d3a47d0caf71a82dd893ee61ce01f32fc758031a6ec4cf1389248bb833
   Status: Downloaded newer image for hello-world:latest

   Hello from Docker!
   This message shows that your installation appears to be working correctly.
```

Agora veja um exemplo onde a imagem já existe no repositório local:
```sh
   Hello from Docker!
   This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.
```

O comando ```docker image list``` lista todas as imagens do repositório local na máquina host onde o Docker está instalado.

```sh
REPOSITORY                            TAG       IMAGE ID       CREATED         SIZE
dockeridjoseromario/app-node          1.0       19fd2d3c0477   5 days ago      917MB
dockeridjoseromario/app-node-docker   1.0       98514282d9f8   7 days ago      916MB
node                                  14        0f2c7f307e4d   13 days ago     916MB
bash                                  latest    2552d69c6348   2 weeks ago     12.9MB
ubuntu                                latest    6b7dfa7e8fdb   3 weeks ago     77.8MB
hello-world                           latest    feb5d9fea6a5   15 months ago   13.3kB
mongo                                 4.4.6     61ea24dc52c6   17 months ago   423MB
dockersamples/static-site             latest    f589ccde7957   6 years ago     191MB
```

Podemos usar o comando ```docker pull``` antes de criamos o container com o comando ```docker run```. Dessa forma, a imagem é salva no repositório local e não será mais necessário baixa-la do Docker Hub quando rodar o comando ```docker run```.
```sh
   docker pull hello-world
```


# Fluxo da criação de containers

Na imagem a qual vamos executar um container, é definido qual o comando que o container irá executar na inicialização.
 
Vamos fazermos um teste com a imagem ```ubuntu```, a qual está definida o comando ```bash``` na inicialização do container. A flag ```--name``` define o nome do container, senão passarmos o docker irá gerar um nome aleatório. 
```sh
   docker run --name "ubuntu_01" ubuntu
```

Então ele subiu o container e executou o comando bash. O comando bash fez o que tinha que fazer, e o container foi encerrado por que já não tinha mais nenhum processo em aberto segurando a existência do container.

Vamos executarmos o comando ```docker ps -a``` para vermos os ```status``` dos containers (ativos e não ativos) na máquina host. A coluna STATUS diz que o container está encerrado quando o valor é "Exited" e ativo quando o valor é "UP"
```sh
   docker ps -a
```
```sh
   CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
   f62d6d1c74da   ubuntu        "bash"     46 minutes ago   Exited (0) 46 minutes ago             ubuntu_01
   9d2ec51b30fd   hello-world   "/hello"   4 days ago       Exited (0) 4 days ago                 wizardly_mccarthy
```

Obs.: Para que um container permaneça em execução deve ter no mínimo um processo dentro dele. E como só pedimos para ele executar um bash, ele abriu, fez o papel e fechou.


Vamos criamos novamente um container, mas agora com as flag -d -i onde o -d é de detach para rodar o comando em background e o -it em modo interativo.
```sh
   docker run -d -i --name "ubuntu_02" ubuntu
```
```sh
   docker ps -a
```
```sh
   CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
   6f433c1aaef9   ubuntu        "bash"     46 minutes ago   Up 46 minutes                         ubuntu_02
   f62d6d1c74da   ubuntu        "bash"     46 minutes ago   Exited (0) 46 minutes ago             ubuntu_01
   9d2ec51b30fd   hello-world   "/hello"   4 days ago       Exited (0) 4 days ago                 wizardly_mccarthy
```
Veja que agora o STATUS container de nome ```ubuntu_02``` é UP de ativo. 

> DICA                                                                                                                                                
> Podemos acessa o container de ativo de nome ```ubuntu_02``` através do comando ```docker exec -it ubuntu_02 bash``` e ver que existe processo com o comando top do Linux. Para sair do container digite ```exit``` na linha de comando.   

Então senão tivermos cuidado, nós simplesmente acabaremos criando containers zumbi. Eles vão subir e morrer logo em seguida, porque não teremos nenhum processo travando-os.

# Acessando um Container Ativo

Vamos usamos o comando ```docker exec``` para acessarmos o container de nome ```ubuntu_02``` que criamos agora a pouco.
```sh
   docker exec -it ubunto_02 bash
```

Então agora eu estou dentro do terminal do meu container. Então tudo que eu fizer agora, como vimos naquela questão dos namespaces, estará devidamente isolado. Nós temos processo isolado, rede isolada, a intercomunicação de processos, file system, e o Kernel.

Já que estamos no terminal do nosso ```ubuntu_02```, vamos entrar na home e criar um arquivo e depois executar o comando ls. Veja que nosso arquivo está lá.

```sh
   cd && touch eu-sou-um-arquivo.txt && ls
```

Mas se irmos na máquina host e entrarmos na home não aparece nada, porque são sistemas de arquivos isolados, graças ao namespace de MNT. É o file system que está completamente isolado.

Nós podemos fazer diversas coisas agora nesse Ubuntu, porque ele vai estar devidamente isolado do nosso sistema. Nós poderíamos executar os comandos apt, com apt update, apt install, conforme nossa demanda, e vai estar tudo isolado do nosso sistema original.

Vou sair do terminal mais uma vez e executar outro comando como, por exemplo, docker pause e passar o ID do nosso container de novo. Com isso nós podemos também pausar o nosso container.

E eu posso simplesmente despausar esse container com o comando docker unpause.

E se eu tentar acessar agora eu vou conseguir. E se eu der um top vemos que nossa árvore de processos a princípio foi mantida, porque ele mantém todo o nosso fluxo de execução, assim como nossos arquivos. Essa é uma situação menos agressiva em relação ao stop que podemos fazer.
E agora eu posso remover esse meu container com docker rm, que é o comando de remoção, passando o ID do meu container. Com isso ele vai remover.
Se eu criar mais uma vez com o nosso docker run Ubuntu sleep 1d e manter um sleep de um dia, ele vai travar nosso terminal. E por fim, se eu abrir um novo e fizer um docker exec –it 48aac971d7fb bash neste nosso terminal que foi criado, nós acessamos o nosso terminal. Se entrarmos na nossa home com ls o nosso arquivo sumiu.


# Mapeando Port Container

Se subirmos um container que tenha uma aplicação Web rodando na porta ```80``` por ```ex.: http://127.0.0.1/:80```, essa aplicação não será acessível fora do container pois as portas são internas do container, isso acontece devido ao ```namespace NET``` que faz o isolamento das interfaces de rede do container com a máquina host. 
Então a porta ```80``` do meu container não é exatamente uma porta que já está mapeada na minha máquina host. Nesse caso, precisamos expor / mapear a porta interna do container com a ports da nossa máquina host para que a aplicação fique acessível fora do container.
Para isso, usamos as flags ```-P``` ou ```-p```. Onde a ```-P``` maiúsculo gera uma porta aleatória para o nosso host, já com a flag ```-p``` minúsculo nós podemos passar o número da porta do no nosso host que será mapeada com a porta do container. 

> Info: As vezes não é legar usar a flag -P por que ela gera uma porta aleatória para o host e podemos ter problemas de conflito de portas.

Para exemplificar, vamos executarmos o comando ```docker run``` para criar um container com a imagem dockersamples/static-site do Docker Hub. Essa imagem contém um site estático que responde na porta 80. 

> Info: A flag ```-d```, de detached é para não travar o terminal, a ```--name``` define o nome do container e a ```-p``` 8080:80 faz o mapeamento da porta 8080 do host com a porta 80 do container.

```sh
   docker run -d -p 8080:80 --name site dockersamples/static-site
```

Agora execute o comando docker port passando NAME ou ID do container criado para ver as portas mapeadas:
```sh
   docker port static-site
```
Saída:
```sh
   80/tcp -> 0.0.0.0:8080
   80/tcp -> :::8080
```
Agora que a porta ```8080``` da máquina host está mapeada para a porta ```80``` do container, conseguimos acessar a aplicação ```[http://172.0.0.1:8080]``` fora do container.

Para exercitar e entender o funcionamento do isolamento de rede, execute o comando Docker run com a flag ```-P```, e depois execute sem a flag ```-p e -P``` e veja como funciona o isolamento. Execute os comandos ```docker port site``` e ```docker ps -a``` para ver a portas mapeadas e os containers ativos respectivamente.

> Dica.: Execute o comando ```docker exec –it site bash```, para acessar o container criado, e depois o comando ```curl http://172.0.0.1:80``` para testar o acesso a aplicação de dentro do container.

Para finalizar, vimos que mesmo com o isolamento de rede, podemos fazer o mapeamento de portas host / container para expor nossa aplicação de forma que ela fique acessível fora do container.


# Entendendo e criando imagens Docker

Uma imagem nada mais é do que um conjunto de camadas. Onde cada camada é independente, por exemplo, cada uma tem o seu respectivo identificador.
Quando comando ```docker run``` é executado pela primeira vez para uma imagem, a imagem é baixada para o repositório local do docker. Caso ele precise dela novamente, primeiro procura no repositório local e senão encontrar procura no repositório remoto Docker Hub. 

Podemos ver as imagens que temos baixadas no repositório local do docker através do seguinte comando:

```sh
   docker images
```
```sh
REPOSITORY                TAG     IMAGE ID       CREATED       SIZE
bash                      latest  2552d69c6348   13 days ago   12.9MB
ubuntu                    latest  6b7dfa7e8fdb   2 weeks ago   77.8MB
hello-world               latest  feb5d9fea6a5   15 months ago 13.3kB
dockersamples/static-site latest  f589ccde7957   6 years ago   191MB
```

Para sabemos mais detalhes sobre a imagem, podemos usar o comando ```docker inspect``` passando o ```ID ou Name``` da imagem.

```sh
   docker inspect dockersamples/static-site
```
É retornado um conjunto muito grande de informação detalhadas sobre determinada imagem do nosso Docker local. Como o ID, tag do repositório, digest que foi utilizado para validação da imagem, se tem alguma imagem que é um parent, data de criação, o container, container config, etc. 

Para vermos as camadas da imagem, podemos usar o comando ```docker history``` passando o ```ID ou Name```.

```sh
   docker history dockersamples/static-site
```
```sh
IMAGE      CREATED     CREATED BY                                          
98514282d  3 day ago   ENTRYPOINT ["/bin/sh" "-c" "npm start"]              
<missing>  3 day ago   RUN /bin/sh -c npm install # buildkit              
<missing>  3 day ago   COPY . . # buildkit                             
<missing>  3 day ago   WORKDIR /labs/exemplo-node-docker                      
...........
```
As camadas são aglutinadas, empilhadas umas nas outras, e dessa forma elas formam essa imagem final que é ```dockersamples/static-site```.
Quando o comando ```docker run``` pela primeira vez ou simplesmente um ```docker pull``` para não executar o container, mas só baixar a imagem, o docker faz o download da imagem (das camadas). Mas pode ser que, que no nosso host nós já tenhamos algumas das camadas, então quando executamos um ```pull``` ou ```run```, o docker irá fazer download somente das camadas que não existem no nosso host. 
O Docker é inteligente o suficiente para reutilizar as camadas para compor novas imagens, melhorando a performance já que não duplica informações (camadas). Isso por si só já é muito interessante, por que conseguimos ter a reutilização.

As imagens são ```read only```. Isso significa que não conseguimos modificar as camadas dessa imagem depois que ela foi criada sendo ela imutável. 
Mas quando criamos um container com o comando ```docker run``` é criada uma camada adicional read-write, de leitura e escrita. Digamos que é uma camada temporária em cima da imagem, onde conseguimos escrever informações. E no momento em que esse container é deletado, essa camada extra também é deletada.

Por exemplo, quando acessamos um container com o comando ```docker run –it ubuntu bash```, e criar um arquivo qualquer com o comando ```touch um-arquivo-qualquer.txt```, o arquivo é criado nessa camada temporária de read-write criada com o container.

Um dos fatores que faz os containers serem tão otimizados e leves, além de serem simplesmente processos dentro do nosso sistema, é que quando um container entra em execução, nós estamos sempre reaproveitando a mesma imagem. Pois como a imagem é apenas de leitura, nós podemos ter um, dois, 100 ou 10 mil containers baseados na mesma imagem. A diferença é que cada um desses containers vai ter só uma camada diferente de um para o outro de ```read-write```.

Então no fim das contas o que acontece é que quando definimos um container ou outro baseado na mesma imagem também logo em seguida, o tamanho do container no fim das contas vai ser só o tamanho da camada de escrita que estamos gerando para ele, porque a imagem em si será reutilizada para cada um deles. Isso é muito legal.

## Criando a primeira imagem Docker

O primeiro passo para criamos uma imagem docker, é cria o arquivo de definição Dockerfile. Esse Dockerfile irá conter todos os passos necessários para a criação a imagem.

Vamos usar um projeto de exemplo já existente, então baixe o seguinte projeto que já tem o Dockerfile do repositório no GitHub com o comando:

```sh
   git clone https://github.com/romarioviana/frist-docker-image.git
```
Entre no diretório ```frist-docker-image``` e vizualise o conteúdo do arquivo Dockfile com seu editor preferido.

O que está definido nesse arquivo Dockerfile:
* Então a partir desse momento nós estamos copiando o conteúdo do diretório do nosso host para o diretório de dentro da nossa imagem que irá virar um container;
* 1º comando: Que vamos utilizar imagem do Node na versão 14 como base para nossa imagem;
* 2 º comando: Definir o diretório padrão de trabalho onde os comandos serão executados no container;
* 3 º comando: Defini variável com o valor da porta, que será usar em tempo de build da imagem com o valor;
* 4 º comando: Defini variável de ambiente com o valor da porta, que será usada pela aplicação dentro do container;
* 5 º comando: Defini a exposição da porta que a aplicação irá usar dentro do container;
* 6 º comando: Defini o diretório do host de onde será copiar o conteúdo, para o diretório da imagem no container. Onde está o nosso ```Dockerfile``` na máquina host, ```frist-docker-image```, para a pasta dentro da nossa imagem ```/app-node``` que foi definida como o WORKDIR.
* 7 º comando: Define a execução do comando ```npm install``` enquanto a imagem estiver sendo criada.
* 8 º comando: Define por fim, quando o container for executado a partir dessa imagem, o comando executado será o ```npm start```.

Agora que já entendemos as definições do arquivo ```Dockerfile```, vamos gerar a imagem com o seguinte comando:

```sh
   docker build -t dockeridjoseromario/app-node:1.3 .
```

> Info: A flag ```-t``` indica o nome da imagem que será gerada, o ```:``` indica a versão e o ```.``` no final do comando indica que o comando será executado no contexto do diretório atual.

Nesse exato momento, o docker irá pegar a imagem do Node na versão 14 para construir uma nova imagem utilizando essa como base, irá gerar as camadas, irá executar o comando ```npm install``` e por fim irá definir comando ```npm start``` para ser executado na inicialização do container.

Para ver a imagem gerada no nosso repositório local do docker, execute o seguinte comando:

```sh
   docker images 
```
```sh
REPOSITORY                        TAG       IMAGE ID       CREATED         SIZE
dockeridjoseromario/app-node      1.3       e661e4a03f4b   3 hours ago       917MB
```

Vamos rodar um container a partir de nossa imagem criada com o seguinte comando:

```sh
   docker run -d -p 3001:3000 dockeridjoseromario/app-node:1.3
```

> Info: A flag ```-d``` indica para rodar o container em background, ```-p``` faz o mapeamento da ```port 3001 do host``` com a ```port 3000 do container``` e por fiz o parâmetro com o ```nome e versão``` da imagem. PS.: lembra que a porta ```3000``` foi definida no Dockerfile com a instrução EXPOSE.


E agora vá no navegador e tentarmos acessar o “http://localhost:3001”, está tudo funcionando, conseguimos acessar a nossa aplicação agora de maneira conteinerizada.

Então nós criamos nossa própria imagem e executamos um container a partir dela. Isso é muito legal.

> Info: Execute o comando ```docker history dockeridjoseromario/app-node:1.3``` para ver como a imagem foi construída (camadas).

> Dica: O comando ```docker ps -a``` lista todos os containers em execução. O comando ```docker stop $(docker ps -aq)``` para parar todos os containers. 

> Dica: Na documentação do Docker é bem completa com exemplos das instruções para a geração de imagem. https://docs.docker.com/engine/reference/commandline/images/                    
                                                                                                        

## Subindo a imagem para o Docker Hub

Agora vamos fazer o ```push``` da nossa imagem para o Docker Hub. O primeiro passo é que você crie sua conta no [Docker Hub]. Você define seu username, seu e-mail e sua senha, aceita os termos e marca o recaptcha. Depois é só clicar em “Sign Up” e confirmar sua conta por e-mail.

Para subir a nossa imagem para o Docker Hub o primeiro passo que precisamos fazer é autenticar a nossa conta no ```Command Line Interface``` do Docker, para que ele saiba que somos realmente quem nós somos.

Então execute o comando:

```sh 
   docker login -u dockeridjoseromario 
```
```sh
Password:

Login Succeeded
```
> Info: O ```dockeridjoseromario``` é o meu nome de usuário altere para o seu usuároi. Quando você der um ```Enter``` ele vai pedir a senha.

 
Agora que estamos autenticados no DockerHub, execute o comando docker push seguido do nome e versão da imagem para o docker fazer o push para o Docker Hub.

> Info: O primeiro prefixo do nome da imagem deve ser o seu username na conta do Docker Hub, senão você não irá conseguir fazer o push.

```sh
   docker push dockeridjoseromario/app-node:1.3
```
```sh
The push refers to repository [docker.io/dockeridjoseromario/app-node]
f18e1cfdff2a: Pushed
1df05367b153: Pushed
8a3e65dd1c71: Layer already exists
19a3afcb72af: Layer already exists
ae7bdbe53cbf: Layer already exists
8feb478aad9b: Layer already exists
cb5adc24fcf7: Layer already exists
b1721623f622: Layer already exists
713cb2b1e6c1: Layer already exists
c1842b709be1: Layer already exists
371587d8d651: Layer already exists
a416f5060b0c: Layer already exists
1.3: digest: sha256:04d9be7e13261ebe5d1e51eea398bb625a3c1f2849357685dcfa94720f5414bb size: 2840 
```

Agora acesse a sua conta no Docker Hub e verifique se a imagem está lá. 👍 


> Dica: Para alterar o nome de uma imagem basta executarmos o comando docker tag. Então docker tag teste/app-node:1.0 dockeridjoseromario/app-node:1.0.

> Info: Docker Hub é capaz de reutilizar as camadas já existentes também no nosso repositório remoto quando fazemos o segundo push. E isso é muito legal.


# Persistência Dados em Container Docker

Quando containers são removidos, os dados são perdidos, pois a camada read/write criada na criação do container é uma camada temporária.

Para resolver esse problema de persistência, podemos persistir dados em definitivo através de volumes e bind mounts. 

Existem três tipos para persistir dados em um container:
* Bind mount, que é uma maneira com que podemos fazer um build entre o file system do nosso sistema operacional e o sistema de arquivos do nosso container. Então teremos uma ponte entre essas duas partes, que vai persistir essa informação no nosso host.
* Volume, que será gerenciado pelo Docker.
* Tmpfs, que é temporário.

** Bind mounts

Vamos executar o comando ```docker run``` com a flag ```-v``` passando a pasta do meu host e a pasta do container separadas por dois pontos. Por exemplo, dentro do meu host tenho o diretório ```~/mount-docker``` e dentro do container eu terei um diretório chamado ```/app```, onde tudo que for gravado dentro desse diretório será persistido nesse ~/mount-docker no meu host. A flag ```-v``` é usada para fazer o bind de um ponto de montagem.

```sh
   docker run -it --name ubuntu-bind -v ~/mount-docker:/app ubuntu bash
 ```

Agora entre na pasta ```/app``` do seu container e crie um arquivo com o nome ```arq-test-volume.txt```

```sh
   cd app/ && touch arq-test-volume.txt && ls 
```

Abra o gerenciador de arquivos de seu host e veja que o arquivo ```arq-test-volume.txt``` foi persistido na pasta ```mount-docker```. 

Agora pare o container com ```Ctrl + D``` e crie outro container, definindo o mesmo bind mount para a pasta ```/app```.

```sh
   docker run -it --name ubuntu-mount -v ~/mount-docker:/app ubuntu bash
```

Agora execute o comando ```cd app && ls ``` e veja que o “arq-test-volume.txt” ainda aparece. Isso é por que que o arquivo foi persistido na máquina host e não no container.

Dessa forma conseguimos persistir informações entre containers de maneira prática.

> Info: Outra forma de fazer o bind mounts é usar a flag --mount ao inves da flag –v . 


## Volumes

A segunda solução ```volume```, que é a mais recomendada para se usar, pois os ```volumes``` são áreas gerenciadas pelo próprio Docker dentro do file system da máquina host. Onde os dados continuam sendo persistidos dentro da máquina host original, mas em uma área gerenciada pelo Docker tornando o processo mais seguro.

O primeiro passo para trabalhar com ```volumes``` é criar o volume com o comando:
```sh
   docker volume create meu-docker-volume
```

Para listar os volumes execute o comando:
```sh
   docker volume ls
```
```sh
DRIVER    VOLUME NAME
local     meu-docker-volume
```

Agora vamos executar o comando ```docker run``` com a ```flag -v```, só que agora ao invés de colocarmos o caminho da nossa pasta do host, vamos passar o nome do volume que acabamos de criar e em seguida listar o conteúdo da pasta ```/app```.

```sh
   docker run -it --name ubuntu-volume -v meu-docker-volume:/app ubuntu bash
```
```sh
   cd app && ls
```

Veja que está vazio, isso por que mais que a pasta ```/app``` seja igual, agora nós estamos utilizando um ponto dentro do nosso host diferente. Antes estávamos utilizando o diretório na nossa home, mas agora estamos usando o volume ```meu-docker-volume``` gerenciado pelo Docker.

Vamos criar um arquivo qualquer com o comando ```touch arquivo-qualquer.txt```, sair do container com ```CTRL + D```, criar um novo container e em seguida listar o conteúdo da pasta ```/app``` desse novo container.
```sh
   docker run -it --name ubuntu-volume-dois -v meu-docker-volume:/app ubuntu bash
```
```sh
   cd app && ls
```
Veja que o arquivo ```arquivo-qualquer.txt``` está lá na pasta ```/app```.

Vamos executar o comando ```docker volume inspect``` para conseguimos informações do volume, entre elas o caminho de montagem do volume no nosso host.
```sh
   docker volume inspect meu-docker-volume
```
```
[
    {
        "CreatedAt": "2022-12-28T22:22:01-03:00",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/meu-volume/_data",
        "Name": "meu-volume",
        "Options": {},
        "Scope": "local"
    }
]
```
 
Veja que o ponto de montagem é ```/var/lib/docker/volumes/meu-volume/_data```. 
Info: para acessar essa pasta você precisa estar logado com o super usuário, o comando sudo antes do comando cd não é suficiente.

Agora sabemos onde os nossos arquivos estão, e apesar do volume ser gerenciado pelo Docker, conseguimos utilizar os comandos do Docker para gerenciar esse volume. O comando ```docker volume --help``` mostra todas a opções, onde podemos inspecionar, remover, listar os nossos volumes.

Agora não dependemos diretamente de uma estrutura de pastas específicas do nosso sistema operacional. Sabemos como armazenar e reutilizar arquivos entre execuções de containers, o que é muito útil para aplicações stateful.


## Tmpfs

Chegamos ao terceiro tipo que podemos utilizar de persistência com o Docker, que são os tmpfs.
Info: o tipo tmpfs só irá funcionar no host Linux.

A diferença  para os outros dois tipos, é que agora não vamos utilizarmos a flag -v, pois ele tem uma flag própria que é --tmpfs. Então vamos criamos um novo container e listar o conteúdo da pasta ```/app```:

```sh
  docker run -it --name ubuntu-tmpfs --tmpfs=/app ubuntu bash
```
```sh
   cd app && ls
```

Repara a pasta ```app``` está com um fundo verde, assim como a pasta tmp. E isso significa que é uma pasta temporária e está sendo escrita na memória do nosso host.

A ideia do ```tmpfs``` é basicamente persistir dados na memória do seu host, e não na camada de ```read-write``` do container.

Isso é importante, por exemplo, quando temos algum dado sensível que não queremos persistir na camada de read-write por questões de segurança, mas precisamos tê-los de alguma maneira.

Então Essa é a ideia do tmpfs. Onde caso queiramos colocar algum dado temporário que não deve ser armazenado de maneira alguma na camada de read-write, podemos utilizar o tmpfs também.


# Conhecendo as Redes do Docker

Entendemos como o container se comunica com o nosso host através do mapeamento de portas, mas agora precisamos sabermos como os containers se comunicam entre si, pois por natureza os containers são isolados. Por exemplo, temos uma aplicação back-end e um container que precisa comunicar com o banco de dados que está em outro container.

Quando rodamos o comando ```docker run``` e não passamos a flag ```--network```, o docker configura o container com a rede default que do tipo bridge. E é através dessa rede é que os containers conseguem se comunicar um com o outro.

O docker tem 3 tipos de redes:
* bridge: Que tem seu ID, o driver bridge, e um escopo local;
* host:  Que tem seu ID, o driver host, e um escopo local;
* none:  Que tem seu ID, o driver null, e um escopo local.

Execute o seguinte comando para vermos as redes do docker:
```sh
   docker network ls
```
```sh
   NETWORK ID     NAME      DRIVER    SCOPE
   180335d10093   bridge    bridge    local
   a82723d6da8c   host      host      local
   dc39aabc2d5b   none      null      local
```

## Rede bridge

A ```bridge``` é a rede padrão do docker, por isso nossos containers as receberam ela automaticamente quando a flag ```--network``` é passanda no comando ```docker run```.

Vamos criar um novo container com a flag ```-d``` para o container ficar detechar, a flag ```-it``` para executar em modo interativo, e a flag ```--name``` para darmos um nome ao nosso container:

> Info: Quando não usamos a flag --name o docker gera um nome aleatório.
> Info: Vamos usamos os names dos containers ao invés do IDs para deixar o teste mais didático.

```sh
   docker run -d -it --name container-01 ubuntu bash
```

Executar o comando ```docker inspect``` passando o name do nosso container para ver as configurações do container criado: 
```sh
   docker inspect container-01
```

Veja que no final da saída, tem a parte que fala da Networks bridge. A saída foi compactada para economizar espaço.
```
[
    {
        "Id": "c9d504ac8db19db42e4eb55a2910ee743e861",
        "Created": "2022-12-29T11:52:39.8506207Z"
        ............
        "NetworkSettings": {
            .......
            "MacAddress": "",
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    ...
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.2",
                      ...
                }
            }
        }
    }
]
```

Agora vamos repetir o passo anterior, criando outro container mas passando valor ```container-02``` para a flag ```--name``` e executar o comando inspect novamente.
```sh
   docker run -d -it --name container-02 ubuntu bash
```
```sh
  docker inspect container-02
```
```sh
[
    {
        "Id": "7f2f9cfec633e88c1a661a8ece78ccadf2a21f75fa2",
        "Created": "2022-12-29T11:52:39.8506207Z"
        ............
        "NetworkSettings": {
            .......
            "MacAddress": "",
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    ...
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.3",
                    "IPPrefixLen": 16,
                    ...
                }
            }
        }
    }
]
```

Veja que os dos containers estão na mesma rede bridge, com o mesmo Gateway 172.17.0.1 e o que mudou foram os IPs. Onde o container-01 tem o IP 172.17.0.2 e o outro container-02 tem o IP 172.17.0.3 

Agora sabemos que é possível um container comunicar um com ou outro, pois os dois então na mesma rede. Vamos fazermos um teste par vermos essa comunicação.

Vamos acessar o container ```container-01``` com o comando ```docker exec```.
```sh
   docker exec -it container-01 bash
```

Agora vamos instalar o PING pois essa imagem ubunto que usamos não vem com o PING instalado.
```sh
   apt-get update && apt-get install iputils-ping
```

Agora com o PING instalado vamos fazermos o nosso teste:
```
  ping 172.17.0.3
```
```sh
PING 172.17.0.3 (172.17.0.3) 56(84) bytes of data.
64 bytes from 172.17.0.3: icmp_seq=1 ttl=64 time=1.06 ms
64 bytes from 172.17.0.3: icmp_seq=2 ttl=64 time=0.060 ms
--- 172.17.0.3 ping statistics ---
13 packets transmitted, 13 received, 0% packet loss, time 12442ms
rtt min/avg/max/mdev = 0.044/0.139/1.064/0.266 ms
```

Ufa, a comunicação foi bem sucedida!!!  

Então conseguimos fazer a comunicação entre containers via IP. Mas o problema de fazer a comunicação entre containers por IP é que os containers são suscetíveis a reiniciar e com isso é gerado IPs diferente.

Para evitar esse problema, precisamos criamos a nossa própria rede, para que os containers se comuniquem por nome aos invés de IP.


### Criando nossa propria rede

Como podemos fazer para ter uma comunicação mais estável entre containers? Porque vimos que o IP é uma coisa que não podemos garantir.

Para termos uma comunicação estável entre os containers, a comunicação deve ser feita via host name, onde para isso precisamos dar um nome para o container com a flag ```--name``` e passar também um nova flag ```--network```.

Sabemos que temos as redes que já são padrão do Docker: a bridge, a host e a none. Mas para que consigamos fazer a comunicação entre containers via host name nós precisamos criar nossa própria rede com o comando com o seguinte comando:
 
> Info: Vamos criar uma rede que faça o papel de bridge, então vamos utilizar o driver de ```bridge```. O último parâmetro do comando é o nome da rede.

```sh
   docker network create --driver bridge minha-rede-bridge
```

Vamos verificar como ficou as redes do docker agora:
```sh
   docker network ls
```
```sh
NETWORK ID     NAME                DRIVER    SCOPE
180335d10093   bridge              bridge    local
a82723d6da8c   host                host      local
85241ed0797b   minha-rede-bridge   bridge    local
dc39aabc2d5b   none                null      local
```

Com a nosso rede criada. Vamos criarmos os containers apontando para a nova rede.

```sh
   docker run -d -it --name ubuntu-minha-rede-bridge-01 --network minha-rede-bridge ubuntu bash
```

Execute o comando ```docker inspect``` para ver como ficou a configuração da rede do nosso container ```ubuntu-minha-rede-bridge-01```
```sh
   docker inspect ubuntu-minha-rede-bridge-01
```
```sh
[
    {
        "Id": "25e6f9c3afe7b082130a179fca69475c2df1053adc2",
        "Created": "2022-12-29T15:01:57.0507893Z",
        ...
        "Name": "/ubuntu-minha-rede-bridge-01",
        ...
        "NetworkSettings": {
            "Bridge": "",
            ....
            "Networks": {
                "minha-rede-bridge": {
                    ...             
                    "Gateway": "172.21.0.1",
                    "IPAddress": "172.21.0.2",
                    .....
                }
            }
        }
    }
]
```

Veja que agora dentro da parte de network está a “minha-rede-bridge”, que criamos. Temos outras informações com, o IP ```172.19.0.2``` e com esse Name de ```ubuntu-minha-rede-bridge-01```.


Vamos criarmos outro container, instalar o PING e fazer o teste de comunicação dessa vez através host name.

```sh
  docker run -d -it --name ubuntu-minha-rede-bridge-02 --network minha-rede-bridge ubuntu
```
```sh
   docker exec -it ubuntu-minha-rede-bridge-02 bash
```
```sh
   apt-get update && apt-get install iputils-ping
```
```sh
   ping ubuntu-minha-rede-bridge-01
```
```sh
PING ubuntu-minha-rede-bridge-01 (172.21.0.2) 56(84) bytes of data.
64 bytes from ubuntu_01.minha-rede-bridge (172.21.0.2): icmp_seq=1 ttl=64 time=0.109 ms
64 bytes from ubuntu_01.minha-rede-bridge (172.21.0.2): icmp_seq=2 ttl=64 time=0.244 ms
64 bytes from ubuntu_01.minha-rede-bridge (172.21.0.2): icmp_seq=3 ttl=64 time=0.130 ms
64 bytes from ubuntu_01.minha-rede-bridge (172.21.0.2): icmp_seq=4 ttl=64 time=0.133 ms
64 bytes from ubuntu_01.minha-rede-bridge (172.21.0.2): icmp_seq=5 ttl=64 time=0.131 ms
--- ubuntu_01 ping statistics ---
22 packets transmitted, 22 received, 0% packet loss, time 21094ms
rtt min/avg/max/mdev = 0.074/0.131/0.244/0.029 ms
```

Que lindo!!! 👍  

Repara que ele está fazendo a comunicação para o IP inclusive do container ubuntu-minha-rede-bridge-01. Ele está mostrando que é a 172.19.0.2. 
Conseguimos agora comunicar dois containers via host name com a ```user-defined bridge```.

Nas redes ```user-defined bridges```, ou seja, as redes que são criadas por usuários de bridge, provêm a resolução automática de DNS entre containers.
Então conseguimos agora comunicar diferentes containers via host name para facilitar a comunicação entre eles. 


## Redes none

Agora iremos veremos como funcionam a rede ```none```, que utiliza o ```driver null```.

Vamos criarmos um novo container com a rede ```none``` e depois iremos inspecionar-lo para ver como ficou a configuração de rede. 

```sh
   docker run -d -it --name ubuntu-none --network none ubuntu bash
```
```sh
   docker inspect ubuntu-none
```
```sh
[
    {
        "Id": "fde4b260a338b6b4488be1a21d4057bda164d",
        ...
        "Name": "/ubuntu-none",
        ... 
        "NetworkSettings": {
            "Bridge": "",
            ...
            "Networks": {
                "none": {
                    "IPAMConfig": null,
                    "Gateway": "",
                    "IPAddress": "",
                    "IPPrefixLen": 0,
                    "IPv6Gateway": "",
                    "DriverOpts": null
                }
            }
        }
    }
]
```

Veja que a parte Networks ele está utilizando a rede none e que não tem IP configurado. Isso quer dizer que quando utilizamos o driver none, estamos simplesmente falando que esse container não terá qualquer interface de rede vinculada a ele. Ele ficou completamente isolado a nível de rede.


## Redes host

Agora iremos veremos como funcionam a rede ```host```, que utiliza o ```driver host```. Essa ao contrário da rede none, dá acesso direto ao nosso container sem tem que fazermos o mapeamento de port que vimos na sessão [Mapeando Port Container].

Vamos criarmos um novo container com a rede ```none``` e depois iremos inspecionar-lo para ver como ficou a configuração de rede. 


Vamos criarmos um novo container com a rede ```host``` e depois iremos inspecionar-lo para ver como ficou a configuração de rede. A imagem desse container será a que criamos na sessão  [Entendendo e criando imagens Docker] para podemos fazer o teste de acessar a aplicaçõa no browser. 
> Info: lembrando que essa imagem expõe a porta 3000.

```sh
   docker run -d -it --name app-node --network host dockeridjoseromario/app-node:1.3 bash
```
Agora abra uma aba do seu navegador e tentar acessar essa aplicação http://localhost:3000, que legal funcionou!!! 👍 

A rede host retira quaisquer isolamentos que tenha entre a interface de rede do container e do host. Isso porque utiliza o driver host, que quer dizer que está utilizando a mesma rede da máquina host.

> Info: Caso tivesse alguma outra aplicação rodando na porta 3000 do host, daria um problema de conflito de portas, pois a interface de rede seria a mesma.

> Dica: O comando ```docker stop container $(docker ps -aq)``` interrompe todos os containers em execução.


# Exemplo de Comunicação entre Dois Containers

Vamos subirmos agora dois containers, um com a imagem de uma aplicação NODE.js que irá comunicar com o banco de dados MongoDB em outro container. 
Vamos primeiro baixar as imagens do Docker Hup para o nosso docker local com o comando docker pull

```sh
  docker pull mongo:4.4.6
  docker pull dockeridjoseromario/books:1.0
```

Agora vamos criamos um container com a imagem do MongoDB configurando e a rede que criamos na sessão anterior.
> Info: Executar o comando ```docker network ls``` para ver as redes.

```sh
$ docker run -d --name mongo --network minha-rede-bridge  mongo:4.4.6
```

Agora vamos criarmos o container com a imagem da aplicação books que irá acessar o banco de dados MongoDB, observe que também iremos fazermos o mapeamento de portas com a ```flag -p``` para que possamos acessar o container do nosso hosts.
> Info: Nesse caso é preciso fazer o mapeamento de portas, porque não podemos utilizar a rede host. Porque estamos utilizando a rede ```minha-rede-bridge``` para comunicar com o MongoDB.

```sh
$ docker run -d -it --name books --network minha-rede-bridge -p 3000:3000 dockeridjoseromario/books:1.0
```

Vamos abrir uma nova aba no meu navegador, acessar o endereço ```http://localhost:3000```. Mas veja que não tem nada, mas isso é por que temos que acessa o endpoint ```http://localhost:3000/seed``` para popular o banco de dados. Agora sim, si atualize a página ```http://localhost:3000```  verá que todos os dados do banco estão sendo carregados na nossa aplicação.

Nossa aplicação node que é uma aplicação back-end e front, ela comunica com o banco de dados para exibir as informaçãos de livros para o usário. 👍


# Automatizando com o Docker Compose

O ```Docker Compose``` nada mais é do que uma ferramenta de coordenação de containers. Não confunda com orquestração, são coisas diferentes.

Então o ```Docker Compose``` vai nos auxiliarmos a executar e a compor diversos containers em um mesmo ambiente, através de um único arquivo de definição ```docker-compose.yml```.

Vamos usar um projeto de exemplo já existente, então baixe o seguinte projeto que já tem o ```docker-compose.yml``` do repositório no GitHub com o comando:
```sh
   git clone https://github.com/romarioviana/docker-compose.git
```

Iremos fazermos basicamente a mesma coisa que fizemos na sessão anterior na linha de comando, mas agora a configuração fica em um único arquivo de definição que irá automatização do nosso ambiente. E essa automatização será coordenada pelo Docker Compose através de comandos.

Entre no diretório ```docker-compose``` e vizualise o conteúdo do arquivo ```docker-compose.yml``` com seu editor preferido.

Vamos explicar a estrutura do arquivo

```sh
version: “3.9” → define a versão do nosso yml
services: → onde definimos todos os serviços 
  mongo → definimos o nosso serviço para o MongoDB
    image: mongo:4.4.6 → define qual a imagem e versão do MongoDB.
    container_name: mongo → define o nome do nosso container 
    networks: → onde definimos a nossa rede
      compose-bridge → definimos a rede que será usada
  books → definimos o nosso serviço para a aplicação Alura-books
    image: dockeridjoseromario/books:1.0 → define qual a imagem e versão da books.
    container_name: app-node-books → define o nome do nosso container 
    networks: → onde definimos a nossa rede
      compose-bridge → definimos a rede que será usada
    ports: → onde definimos o mapeamento de portas do container com o nosso hosts
      3000:3000 → porta 3000 do host será mapeada para a porta 3000 do container
    depends_on → onde definimos as dependência do serviço, só irá rodar após as dependências
      mongo → define que o serviço só irá rodar após o serviço mongo terminar
networks: → onde definimos as nossas redes
  compose-bridge: → define o nome da nossa rede
    driver: bridge → define o tipo da nossa rede
```
 
Então observe que fizemos basicamente o que fizemos na linha de comando, só que tudo foi definido só em um ```docker-compose.yml```.

Agora vamos abrirmos um terminal nesse diretório ```docker-compose``` que eu já tenho o arquivo docker-compose.yml, e vamos executar o comando ```docker compose``` com a flag ```up``` que é reponsável por criar e inicializar os containers.
> Info: Não coloquei em modo detached para entendermos o que ele está fazendo, veja a saída. A saída foi compactada para economizar espaço.

```sh 
 docker compose up
```

```sh
[+] Running 2/2
 ⠿ Container mongo          Created                                                                                                                                    0.2s
 ⠿ Container app-node-book  Created                                                                                                                                    0.1s
Attaching to app-node-book, mongo
mongo          | {"t":{"$date":"2023-01-20T23:26:09.467+00:00"},"s":"I",  "c":"CONTROL",  "id":23285,   "ctx":"main"}
mongo          | {"t":{"$date":"2023-01-20T23:26:09.510+00:00"},"s":"W",  "c":"ASIO",     "id":22601,   "ctx":"main"}
mongo          | {"t":{"$date":"2023-01-20T23:26:09.512+00:00"},"s":"I",  "c":"NETWORK",  "id":4648601, "ctx":"main"}
mongo          | {"t":{"$date":"2023-01-20T23:26:09.520+00:00"},"s":"I",  "c":"STORAGE",  "id":4615611, "ctx":"initandlisten","msg"}}
app-node-book  |
app-node-book  | > books@1.0.0 start
app-node-book  | > node server.js
app-node-book  |
app-node-book  | (node:18) DeprecationWarning: `open()` is deprecated in mongoose >= 4.11.0, use `openUri()` instead, or set the `useMongoClient` option if using `connect()` or `createConnection()`. See http://mongoosejs.com/docs/connections.html#use-mongo-client
app-node-book  | (Use `node --trace-deprecation ...` to show where the warning was created)
app-node-book  | Server initialiazed on port 3000
mongo          | {"t":{"$date":"2023-01-20T23:26:12.589+00:00"},"s":"I",  "c":"NETWORK",  "id":22943,   "ctx":"listener","msg":"Connection accepted","attr":{"remote":"172.19.0.3:34666","connectionId":1,"connectionCount":1}}
mongo          | {"t":{"$date":"2023-01-20T23:26:12.603+00:00"},"s":"I",  "c":"NETWORK",  "id":51800,   "ctx":"conn1","msg":"client metadata","attr":{"remote":"172.19.0.3:34666","client":"conn1","doc":{"driver":{"name":"nodejs","version":"2.2.27"},"os":{"type":"Linux","name":"linux","architecture":"x64","version":"5.10.16.3-microsoft-standard-WSL2"},"platform":"Node.js v19.4.0, LE, mongodb-core: 2.1.11"}}}
app-node-book  |
app-node-book  |  Mongoose! Connected! mongodb://mongo:27017/books
``` 

Agora temos garantia de que está tudo em execução. Se voltarmos ao nosso navegador e acessar o endereço ```http://localhost:3000```. Mas veja que não tem nada, mas isso é por que temos que acessa o endpoint ```http://localhost:3000/seed``` para popular o banco de dados. Agora sim, si atualize a página ```http://localhost:3000```  verá que todos os dados do banco estão sendo carregados na nossa aplicação.

Voltarmos ao terminal e der um ```Ctrl + C``` para destruir os containers. E agora vamos rodar o comando dessa vez com a flag ```-d``` para executarmos em modo detached.
```sh
  docker compose up -d
```

Aguns comandos do docker compose:
* ```docker compose ps```: para ver os serviços criados;
*```docker compose stop```: para parar os serviços;
*```docker compose down```: para remover os contêineres e a rede que foi criada;
* Tem muitos comando para controlar os nossos containres através do docker compose. Para conhecer sobre outro comando execute o comando docker compose ```--help```

Chegou o fim dessa jornada 👍 
 
Existem algumas coisas que seriam interessantes fazer, como a sessão de deploy, que permite fazer toda uma configuração de, por exemplo, número de réplicas: quantos containers de determinado serviço você quer; a parte de placement, como você vai ajustar isso a nível de paralelismo e tudo mais. Só que para isso teríamos que usar o Docker em modo swarm e o Docker stack deploy que não é o nosso caso no momento. 



[README]: ../#readme
[Cgroups]: https://access.redhat.com/documentation/pt-br/red_hat_enterprise_linux/6/html/resource_management_guide/ch01
[Docker Hub]: https://hub.docker.com 

