## Histórico de Revisão

| Data       | Responsável          |Versão   | Mudança realizada                            |  
|------------|----------------------|---|--------------------------------------------------- |
|**23/03/17**|  Vinícius Carvalho   | 1.0  | Criação do Tutorial de instalação               |

## Vagrant

### 1 Instalações necessárias
* Vagrant: https://www.vagrantup.com/downloads.html.  
* Virtualbox: https://www.virtualbox.org/wiki/Downloads

### 2 Principais comandos
#### 2.1 Inicia a máquina virtual mantendo-a no virtualbox
`$  vagrant up --provider=virtualbox`

#### 2.2 O vagrant provision atualiza a box com os scripts do puppet e do shell.
`$ vagrant provision`

#### 2.3 Devemos entrar na maquina virtual através do comandos
`$ vagrant ssh`

#### 2.4 A pasta com o projeto pode ser encontrada com o seguinte comando
`$ cd /vagrant/SIGS`

### 2.5 Para rodar a aplicação execute o comandos
`$ rails server -b 192.168.2.15`


#### 2.6 Agora para acessarmos o SIGS colocamos o endereço IP disponível na arquivo VagrantFile na url do browser.
`http://192.168.2.15:3000 `

#### 2.4 Para encerrar a box, digite no terminal:
`$ vagrant halt`

* Caso queira destruir a máquina virtual criada, utilize o ''vagrant destroy'' que remove todos os traços do ambiente de desenvolvimento .
`$ vagrant destroy`
