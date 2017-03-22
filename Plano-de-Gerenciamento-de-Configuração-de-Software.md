## Histórico de Revisão

| Data       | Responsável          |Versão   | Mudança realizada                            |  
|------------|----------------------|---|--------------------------------------------------- |
|**16/03/17**|  Vinícius Carvalho   | 0.1  | Criação do Documento de Configuração de Software| 
|**18/03/17**|  Vinícius Carvalho   | 0.2  | Inserção dos subtópicos "Visão Geral","Finalidade" e "Escopo"| 
|**18/03/17**|  Vinícius Carvalho   | 0.3  | Inserção do tópico "Ambiente"                   |

## 1 Introdução
O Plano de Gerência de Configuração do XXX apresenta todas as tarefas do Gerenciamento de Configuração e Mudanças no projeto, para garantir a sua integridade e manter o domínio das mudanças ocorridas durante o desenvolvimento. Neste documento detalha-se toda a infraestrutura utilizada nesse projeto.

### 1.1 Visão Geral
Esse plano de Gerenciamento de Configuração de Software possui como diretrizes uma organização em responsabilidades do projeto, modelo de GCS e as respectivas ferramentas utilizadas, e por fim resultados da implantação do gerenciamento.

### 1.2 Finalidade
A implantação deste plano tem por finalidade diminuir as ocorrências de problemas na configuração da aplicação em outros ambientes, além de garantir maior qualidade no desenvolvimento de testes da aplicação, assegurando que as entregas de software aceitas estejam no nível aceitável definido pela equipe de gerência e configuração.

### 1.3 Escopo
O estabelecimento do plano de configuração de software tem por objetivo o uso e adequação de uma ferramenta de controle da instalação da aplicação, preparar ambiente de desenvolvimento, integrar ferramenta de controle de testes e por fim relatar os resultados da implantação da gerência de configuração de software. Para isso, devem ser seguidas diretrizes apresentadas em tópicos pelo plano de gerência.

### 1.4 Definições, Acrônimos e Abreviações
|Termo   |Significado                                                                             |
|--------|----------------------------------------------------------------------------------------|  
|_Baseline_|Conjunto de itens de configuração que conseguiram um estado comprovado de estabilidade. |                 
|GCS     |Gerência de Configuração de _Software_                                                    |
|CR      |Solicitação de Mudança (_Change Request_)                                               |  


## 2 Organização

### 2.1 Identificação dos documentos
Todos os artefatos produzidos devem manter o nome seguindo o título do artefato sem abreviação.
Ex:`Plano de Gerência de Configuração`.
Os únicos artefatos que podem ter abreviação são os `Casos de Uso`. Neste caso, o nome do artefato deverá ser: `UC<Número> - <Nome do caso de uso>`.

### 2.2 Localização dos Artefatos
Todos os artefatos devem estar localizados nesta wiki e dentro de sua categoria. As categorias são:
* 1 - a definir
* 2 - a definir
* 3 - a definir

### 2.3 Versão dos Artefatos
O versionamento dos artefatos será feito por tabela de Histórico de Versão no próprio documento e também pelo próprio Serviço de _Web Hosting_ Compartilhado Github,onde cada alteração deve ser feita diretamente no artefato na wiki. 

### 2.4 _Baseline_ do Projeto

A baseline será gerada a cada fim de iteração do projeto, tendo assim um incremento no número da versão do sistema `1.0`, no caso de atualizações e correções de erros em versões passadas, deve-se utilizar o código da versão anterior sendo que o dígito após o "ponto" deve ser acrescido um `1.1`.

### 2.5 _Branches_
Essa seção determina as políticas de _branches_ utilizada no processo.

* Só poderão ser criadas _branches_ relacionadas a casos de usos à serem implementados ou para mudanças no sistema; 
* O nome da _branch_ deve seguir o modelo `uc<número do caso de uso em dois dígitos>_<nome do caso de uso>` ou `cr<número da _milestone_>_<número da issue>_<nome da _issue_>`.
Obs.: Se o nome do caso de uso/mudanças no sistema conter espaços, estes devem ser substituídos por `underline` e todas as letras devem ser minúsculas.
 

## 3. Controle de Mudança

### 3.1 Milestones
As solicitações de mudanças devem ser criadas através de _issues_ disponibilizadas neste repositório. Deve ser criada uma _milestone_ com o título `<CRXX>`, a descrição deve conter a informação de quais casos de uso essa _milestone_ irá afetar e deve haver uma data limite para conclusão.

### 3.2 Issues
Após a criação da _milestone_, deve ser criado uma _issue_ para cada solicitação de alteração. Cada _issue_ deve ter um título simples que dite a mudança. Na descrição deve haver:
* Data da Solicitação;
* Data da Aprovação;
* Quem aprovou a alteração;
* Especificação da alteração. 

A _issue_ deve ser ligada a sua _milestone_. O uso da _milestone_ é para agrupar algumas solicitações em um pacote de alterações com prazo de entrega.

## 4. Commits

### 4.1 Casos de uso
Os nomes dos commits devem ser relevantes ao conteúdo inserido ou retirado do repositório. Devem ser inscritos em língua Inglesa e conteúdo significativo, suficiente para identificação do que e onde houve alteração de código.
> Exemplo: ` git commit -m "Added first list of mailing lists in manage subscriptions"`

### 4.2 Solicitação de Mudanças
Deve seguir o tópico 4.1 e no conteúdo do _commit_ e deve haver o código da _issue_ gerado pelo Github.
> Exemplo: ` git commit -m "issue #X Added first list of mailing lists in manage subscriptions"`

## 5. Ambiente
### 5.1 Vagrant
  
O Vagrant é uma ferramenta para a construção de ambientes de desenvolvimento completo, permite a criação rápida de ambientes virtuais auxiliando a criação da infraestrutura para a realização de testes, desenvolvimento ou provisionamento de ambientes utilizando uma das soluções de virtualização mais comuns, o Virtualbox, no caso desse trabalho.

### 5.1.1 Instalações necessárias
* Vagrant: https://www.vagrantup.com/downloads.html.  
* Virtualbox: https://www.virtualbox.org/wiki/Downloads 

### 5.1.2 Principais comandos
#### 1. Inicia a máquina virtual mantendo-a no virtualbox 
`$  vagrant up --provider=virtualbox`

#### 2. O vagrant provision atualiza a box com os scripts do puppet.
`$ vagrant provision` 

#### 3. Agora para acessarmos o XXX colocamos o endereço IP disponível na arquivo VagrantFile na url do browser.
`http://... `

#### 4. Para encerrar a box, digite no terminal:
`$ vagrant halt`

#### 5. Para entrar na box via ssh, digite no terminal:
`$ vagrant ssh `

* Caso queira destruir a máquina virtual criada, utilize o ''vagrant destroy'' que remove todos os traços do ambiente de desenvolvimento . 
`$ vagrant destroy`

### 5.2 Puppet 
É uma ferramenta livre que usa uma linguagem declarativa para configurar sistemas operacionais. Ele automatiza o processo de entrega de software, permitindo o provisionamento de máquinas físicas ou virtuais, a orquestração, a emissão de relatórios, ou ainda a distribuição de códigos em fase inicial de desenvolvimento, testes, lançamentos ou atualizações.

A automatização da instalação de pacotes foi realizada através do provisionador Puppet, os comandos deste provisionador são escritos em arquivos chamados ''manifests'', com uma linguagem baseada no Ruby. O ''manifest'' utilizado no projeto está exemplificado a seguir, nele é executado um ''update'' do sistema e são instaladas as seguintes dependências: ...

O puppet na declaração de suas classes tem alguns comandos que podem ser utilizados, os usados aqui foram o exec{}(executa shell code), o package{}(gerencia pacotes), file{}(gerencia arquivos) e service{}(gerencia serviços)


### 5.3 TravisCI
O Travis CI proporciona um ambiente de build padrão e um conjunto padrão de etapas para cada linguagem de programação. É possível personalizar qualquer passo neste processo através do arquivo '''.travis.yml'''. O Travis CI usa o arquivo .travis.yml na raiz do repositório para tomar conhecimento sobre o projeto e como  a build deve ser executada. O travis.yml pode ser escrito de forma minimalista ou detalhado. Alguns exemplos de que tipo de informação o arquivo .travis.yml pode ter:
* Que linguagem de programação o projeto usa;
* Quais comandos ou scripts devem ser executados antes de cada compilação (por exemplo, para instalar ou clonar as dependências do projeto);
* Qual comando é usado para executar o conjunto de testes.

#### 5.3.1 Motivação
As principais motivações para a escolha do Travis CI foram:
* Ele é gratuito para repositórios públicos;
* Ser um serviço de Integração Contínua na nuvem que pode ser conectado a repositórios no GitHub;
* Notifica o usuário (por e-mail) sobre resultados da build;
* Vasta documentação;
* Rápida curva de aprendizado.

##### Acesse https://travis-ci.org/ para acompanhar o status do build.

## 6. Ferramentas
A tabela abaixo descreve as ferramentas que serão utilizadas no desenvolvimento do DeManS.

|Ferramenta   |Descrição                                                                             |
|-------------|--------------------------------------------------------------------------------------|  
|Travis CI    | Integração Contínua                                                                  |
|WhatsApp     | Comunicação da Equipe                                                                |
|Google Drive | Armazenamento do material de apoio à equipe                                          |