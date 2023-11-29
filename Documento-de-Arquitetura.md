# 1.Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Gerenciamento de Chaves, desenvolvido na disciplina Análise e Projeto de Sistemas, que possui como cliente principal funcionários, professores, diretores e alunos do Campus Angical que necessitam de um sistema capaz de resolver problemas como entrega das chaves, perda de chaves, dificuldade na localização das chaves e etc. 
## 1.2 Escopo
Esta página documenta os assuntos relacionados as visões dos casos de uso dos usuários.

# 2.Visão dos Casos de Uso
![casosdeuso (3)](https://github.com/sarahlayara34/problema/assets/129609198/8720d3a9-b36e-43d6-ac15-6997faef07de)

## 2.1 Atores de Casos de Uso
| Ator  | Funcionalidade |
| ------------- | ------------- |
| Usuário  | O usuário irá receber, transferir, localizar e transferir a posse da chave.   |
| Coordenador  | O Coordenador, além de ser um usuário, poderá autorizar a posse da chave  |
| Porteiro  | O porteiro é responsável por manter a chave e pelo gerenciamento  |

#2.2 Descrição de Casos de Uso
| Casos de Uso  | Descrição |
| ------------- | ------------- | 
| UC01 - Cadastrar|  Registrar informações dos usuários que estão com as chaves  | 
| UC02 - Autorização| Permitir cadastrar posse de chave sob consentimento de um Coordenador  | 
| UC03 - Localizar|  Identificar usuário com posse da chave | 
| UC04 - Transferir | Passar posse da chave para outro usuário | 
| UC05 - Notificar | Sinalizar usuário, quando o horário limite da entregar tiver excedido / limite  | 




# 3.Visão Lógica
## 3.1 Classe
![classes2](https://github.com/sarahlayara34/problema/assets/129609198/9431ebd4-7273-4f22-b59a-a3f0f07b3a3f)

## 3.2 Colaboração entre Classes
  O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
## 3.2.1 Cartão CRC

![Captura de tela de 2023-11-29 09-52-06](https://github.com/sarahlayara34/PROJETO-Chaves/assets/144694344/7e13ea1d-2ab1-4696-bdc1-90b1efcec874)

## 3.2.2 Lógica das Responsabilidades
 **Classe**: Posse                                                 
 **Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave para um usuário.
* Criar um objeto usuário com os dados repassados.
* Criar um objeto chave com os dados repassados.
* Verificar se o usuário existe
* Verificar se a chave existe
* Verificar se a chave está disponível
* Verificar autorização do usuário para posse da chave

**Responsabilidade**: Em aberto() - Cadastrar a posse de uma chave para um usuário.
* Verificar as posses sem data de devolução
* Criar uma lista de posses em abertos
* Mostrar a posse do usuario


**Responsabilidade**: notificar() - Enviar aviso para o usuário sobre a posse da chave.
* Mostrar as informações do Usuário que contém a posse
* Mostrar as informações da chave 

**Responsabilidade**: transferir() - Transferir a chave para outro usuário.
* Verificar se o usuário existe
* Verificar se a posse existe
* Retirar a posse do usuário
* Cadastrar()

**Responsabilidade**: pesquisar() - Pesquisar a posse.
* Verificar se a chave existe
* Mostrar as informações da chave 
* Mostrar as informações do Usuário que contém a posse



