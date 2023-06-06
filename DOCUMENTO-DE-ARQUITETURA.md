# 1. Introduçao
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto delivery, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal a hamburgueria

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2.Visão dos Casos de Uso
![Figura-11-Diagrama-de-Casos-de-Uso-para-Sistema-Gestor-de-Papelaria](https://github.com/Sebastiaoclecio/Delivery/assets/131199431/1b7b8c46-339c-49f8-9600-749fad2317d6)


## 2.1 Atores de Casos de Uso

Ator | Descrição
-- | --
Adm(proprietario) | O adm irá manter os dados dos funcionarios, dos clientes e poderá consultar os dados dos clientes
cliete | O cliente irá registrar sua entrada e saída e poderá consultar seus dados
funcionario | O responsável pode consultar os dados do cliente e será notificado da sua entrada e saída
gerente | O gerente pode registrar nota e consultar dados dos clientes

## 2.2 Descrições de Casos de Uso
Caso de Uso | Descrição
-- | --
UC01 - Manter pedidos | Criar, alterar ou deletar um pedido.
UC02 - Registrar pedido | Registrar um novo pedido para um cliente.
UC03 - Registrar avaliaçao | Registrar uma nova avaliaçao de um cliente.
UC04 - Registrar notificação | Registrar notificação para o cliente.
UC05 - Manter funcionarios | Criar, alterar ou deletar um funcionario 
UC06 - Consultar cliente | Fazer a busca pelo o histórico de pedidos de um cliente.
UC07 - Visualizar número de pedidos | Acessar o número de pedidos de um determinado cliente.
UC08 - Visualizar notas | Acessar o notas de avaliaçao de um determinado cliente.
UC09 - Visualizar reclamaçoes | Acessar o número de relcamaçoes de um determinado cliente.
UC10 - Dar nota | Adicionar notas dos pedidos.
UC11 - Registrar entrada/saída | Registrar a hora de entrada ou saída das entregas.
UC12 - Notificar os clientews | Mandar SMS para os clientes após entrada/saída do pedido.
UC13 - Manter os funcinarios | Criar, alterar ou deletar um membro .
UC14 - Fazer login | Acessar funcionalidades do sistema.

# 3. Visão Lógica
## 3.1 Classe
![diagrama-de-classe](https://github.com/Sebastiaoclecio/Delivery/assets/131199431/3e5e751c-d96f-4e60-a191-e8eb3db3f587)

