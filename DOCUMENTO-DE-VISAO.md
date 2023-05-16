#  Introdução
## 1.1 Propósito
Este documento tem como objetivo definir e organizar as características sobre o desenvolvimento da solução delivery.
### 1.2 Escopo
Este projeto tem como finalidade suprir a necessidade de controle e gerenciamento de delivery referente a hambugueria,
buscando uma solução em software para substituir um sistema previamente implementado, sendo que, deve possuir como característica fundamental a confiabilidade.

O software, a ser implementado, deve monitorar os processos de pedidos e entregas, mantendo os responsáveis informados.

A soluçao nao incluirá pagamentos onlines,emissao de nota fiscal.

### 1.3 Visão geral

Este documento descreve os detalhes sobre as características do software a ser desenvolvido, especificando os problemas que estimularam a criação dessa solução em software. O documento é dividido da seguinte maneira: inicialmente é especificado qual problema motivou o desenvolvimento da solução, em seguida as partes interessadas são descritas, e por fim todos os recursos, restrições e requisitos do produto são apresentados.


# 2. Posição
## 2.1 Oportunidade de Negócios
A forma como se dá o controle e gestão da hamburgueria, ocorre devido a um controle rudimentar e, em alguns casos, ineficiente em manter os dados relacionados e informar os responsáveis.

Nosso projeto visa solucionar este problema por meio da informatização do sistema de identificação e notificação dos pedidos e entregas.

### 2.2 Instrução do problema

| O problema seria  | a dificuldade no controle das informações quanto aos pedidos realizados|
| ------------- | ------------- |
| que afeta  | os clientes e o proprietario |
| cujo impacto é  |  acumulo de pedidos |
| e uma boa solução seria  |  gerenciar a ordem e a quantidade de pedidos |

### 2.3 Instrução de posição do produto
|Para |o proprietario |
| --- | --- |
| que | necessitam de uma ferramenta para o controle de pedidos e entregas da hamburgueria|
| o(a) | software desenvolvido é uma aplicação web |
|  que    |faz o controle e informatiza a ordem e quantidade de pedidos, mantendo os responsáveis cientes e aumentando o controle das vrendas    |
| diferente do   |  método tradicional feito manualmente   |
|  nosso produto     | é um alternativa gratuita e funcional para o problema existente. |

# 3 Descrições da parte interessada e do usuário
## 3.1 Resumo da parte interessada
### 
Nome | Descrição | Responsabilidade
-- | -- | --
Equipe de desenvolvimento | Estudantes da Universidade de Brasília da disciplina de MDS. | Desenvolver e Implementar o software.
Equipe de Gestão de Projeto | Estudantes da Universidade de Brasília da disciplina de GPP. | Gerir o desenvolvimento do produto identificando o problema e apontando caminhos e soluções.
Clientes | Centro de Ensino Médio 01 do Gama. | Disponibilizar informações sobre os alunos .

## 3.2 Principais necessidades da parte interessada
###
Necessidade | Prioridade | Interesses | Solução atual | Solução proposta
-- | -- | -- | -- | --
Gerir a vida acadêmica dos alunos. | Alta | Manter o controle diário de entrada/saída dos alunos e controlar as atividades acadêmicas. | Método manual e ineficiente, utilizando também o aplicativo Acadêmicos Total Pais e Filhos. | Exercer uma gerência mais eficiente da vida acadêmica dos alunos com o auxílio de um software com maior confiabilidade que o sistema anterior.
Notificar os responsáveis. | Alta | Informar os responsáveis sobre entrada/saída e vida acadêmica dos alunos | Os responsáveis recebem um SMS sobre a entrada dos alunos, mas não possuem uma forma digital de acessar o histórico do alunos. | Os responsáveis receberão um SMS informando a entrada e saída do aluno, além de uma plataforma web para acessar o histórico escolar do estudante.

# 4 Visão geral do produto
## 4.1 Perspectiva do Produto
###  O sistema irá oferecer uma maneira informatizada e eficiente de controlar a entrada e saída dos alunos utilizando um leitor de códigos de barra, existente na instituição. O leitor vai fazer a identificação de cada aluno através da carteirinha, dessa forma os respectivos responsáveis receberão um SMS informando o horário de entrada ou saída do aluno. Cada responsável terá acesso ao histórico escolar do aluno, que fornecerá informações como: número de faltas, boletim escolar e advertências ou suspensões.
