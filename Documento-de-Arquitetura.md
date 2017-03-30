# Documento de arquitetura

## Histórico de Revisão

| Data       | Responsável          |Versão   | Mudança realizada                                  |  
|------------|----------------------|---|--------------------------------------------------- |
|**29/03/17**|  Bruno Matias Casas     | 0.1  |   Visão de Casos de Uso - Atores                        |   
-----
-----
[1. Introdução](#1-introdução)
[1.1 Finalidade](#1.1-finalidade)
[1.2 Escopo](#1.2-escopo)
[1.3 Definições,Acrônimos e Abreviações](#1.3-definições,acrônimos-e-abreviações)
[2. Representação da Arquitetura](#2-representação-da-arquitetura)
[3. Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)
[4. Visão de Casos de Uso](#4-visão-de-casos-de-uso)
[4.1 Realizações de Casos de Uso](#4.1-realizações-de-casos-de-uso)
[5 Visão Lógica](#5-visão-lógica)
[5.1 Visão geral](#5.1-visão-geral)
[5.2 MVC no Ruby on Rails](#5.2-mvc-no-ruby-on-rails)
[5.2.1 Estrutura de pacotes - Ruby on Raisl](#5.2.1-estrutura-de-pacotes--ruby-on-rails)




## 4. Visão de Casos de Uso

### 4.1 Atores

### 4.1.1 	Coordenador

O Coordenador pode logar no sistema, manter cadastro e solicitar alocações.

### 4.1.2 	SAA

O SAA pode logar no sistema, manter cadastro e gerenciar alocações.

### 4.1.3 	Secretaria de prefeitura

A secretaria pode logar no sistema, manter cadastro, aprovar cadastro e confirmar solicitação
