## Histórico de Revisão

| Data       | Responsável          |Versão   | Mudança realizada                            |  
|------------|----------------------|---|--------------------------------------------------- |
|**23/03/17**|  Vinícius Carvalho   | 1.0  | Criação do Tutorial de instalação               | 

## Vagrant
### 1 Principais comandos
#### 1.1 Inicia a máquina virtual mantendo-a no virtualbox 
`$  vagrant up --provider=virtualbox`

#### 1.2 O vagrant provision atualiza a box com os scripts do puppet.
`$ vagrant provision` 

#### 1.3 Agora para acessarmos o XXX colocamos o endereço IP disponível na arquivo VagrantFile na url do browser.
`http://... `

#### 1.4 Para encerrar a box, digite no terminal:
`$ vagrant halt`

#### 1.5 Para entrar na box via ssh, digite no terminal:
`$ vagrant ssh `

* Caso queira destruir a máquina virtual criada, utilize o ''vagrant destroy'' que remove todos os traços do ambiente de desenvolvimento . 
`$ vagrant destroy`