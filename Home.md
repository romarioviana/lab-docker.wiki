# Tabela de Conteúdo
1. [Criando e gerenciando containers](#Criando-e-gerenciando-containers)
2. [Container](#Container)
3. [Docker Hub](#Docker-Hub)
4. [Fluxo da criação de containers](#Fluxo-da-criação-de-containers)
5. [Acessando um Container Ativo](#Acessando-um-Container-Ativo)
6. [Mapeando Port Container](#Mapeando-Port-Container)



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
   cd 
```
```sh
   touch eu-sou-um-arquivo.txt
```
```sh
   ls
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
   $ docker run -d -p 8080:80 --name site dockersamples/static-site
```

Agora execute o comando docker port passando NAME ou ID do container criado para ver as portas mapeadas:
```sh
   $ docker port static-site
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



                                                                                                                            

[README]: ../#readme
[Cgroups]: https://access.redhat.com/documentation/pt-br/red_hat_enterprise_linux/6/html/resource_management_guide/ch01
[Docker Hub]: https://hub.docker.com 

