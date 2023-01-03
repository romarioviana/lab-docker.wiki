# Tabela de Conteúdo
1. [Lab Infrastructure as Code - IaC](#Lab-Infrastructure-as-Code---IaC)
2. [Construindo a Infraestrutura com Terraform](#Construindo-a-Infraestrutura-com-Terraform)
3. [Configurando Acesso SSH a Máquina AWS](#Configurando-acesso-SSH-a-máquina-AWS)
4. [Configurando Grupo Segurança EC2 AWS](#Configurando-Grupo-Segurança-EC2-AWS)
4. [Provisionando a Infraestrutura com o Ansible](#Provisionando-a-Infraestrutura-com-o-Ansible)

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

É um espaço isolado dentro de um servidor, destinado à execução de aplicativos distribuídos, que permite rodar múltiplos sistemas separados em um único sistema operacional (SO) isoladamente.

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





[README]: ../#readme
[Cgroups]: https://access.redhat.com/documentation/pt-br/red_hat_enterprise_linux/6/html/resource_management_guide/ch01

