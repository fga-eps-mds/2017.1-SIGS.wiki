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

#### 2.2 O vagrant provision atualiza a box com os scripts do puppet.
`$ vagrant provision` 

#### 2.3 Agora para acessarmos o XXX colocamos o endereço IP disponível na arquivo VagrantFile na url do browser.
`http://... `

#### 2.4 Para encerrar a box, digite no terminal:
`$ vagrant halt`

#### 2.5 Para entrar na box via ssh, digite no terminal:
`$ vagrant ssh `

* Caso queira destruir a máquina virtual criada, utilize o ''vagrant destroy'' que remove todos os traços do ambiente de desenvolvimento . 
`$ vagrant destroy`