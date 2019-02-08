# Planning 🔮
*Data de realização:  28 de janeiro de 2019*

###  Participantes

* Maherbson
* Diogo
* Malkes
* Daivid
* Yara
* Letícia
* Raissa 
* Alex 

### META - O QUE FOI PLANEJADO NA SPRINT

* Home: Listagem dos ultimos 10 jogos cadastrados (8) 
* Biblioteca: Listagem de todas as midias disponíveis cadastradas (21) 
* Bugs: Levantados na Review Sprint 02 


## Débitos Técnicos à serem tratados pelo time durante a Sprint👨‍💻

* Testes Instrumentados - Task na lista de itens levantados na Review - Sprint 02 
* Flow do Git - Ficou acordado o seguinte fluxo **[ Develop -> Homolog -> Master ]**
* Definir padrão de nomenclatura de Branch - Ficou acordado o padrão:  **<código do git> _ US _ <estória>** / **<código do git> _ TASK _ <descrição>**  

* Definir padrão de numeração de release : 
  
  Sugestão MAJOR.MINOR.PATCH

    * MAJOR version when you make incompatible API changes,
    * MINOR version when you add functionality in a backwards-compatible manner, and
    * PATCH version when you make backwards-compatible bug fixes.
    * Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

* Paginação: Melhoria de Componente (8) - Estimado mais não priorizado na Sprint 03, sejá feito caso o time conclua os ítens do Sprint Backlog antes do final da Sprint.  


### Ações : 
* Criar nova coluna no board para a atividade de teste por feature  (Test to Release)👁‍🗨 
* Esclarecer o fluxo das telas ✔
* Definição de Pipeline de Front 

## Reunião com Q&A : Como ficou acordado o Fluxo de Testes do App? 
*Data de realização:  04 de fevereiro de 2019*

1️⃣ Durante o refinamento ou reunião de planning o Q&A levanta alguns possíveis cenários de teste que ficarão documentados na estória em **Critérios de Aceitação**.

2️⃣ Durante a Sprint mantém - se a construção de testes unitários e intrumentados conforme definido na DoD e observando os cenários pontuados na estória;

3️⃣ Uma vez concluída a estória, deverá ser gerada uma build para teste de Aceite/Exploratório a ser realizado pelo Q&A ou PO.

4️⃣ No board, atentar para o fluxo de sentido único das atividades ➡: 
* **Product Backlog** : Todas as Estórias do Produto à serem desenvolvidas e mantidas pelos PO´S
* **Sprint Backlog** : Estórias assumidas pelo time como compromisso de entrega no final da Sprint
* **In Progress** : Tarefas em desenvolvimento  
* **Waiting Code Review** : PR enviado para revisão de código aguardando feedback 
* **In Code Review** : PR em revisão de código ou correção segundo indicação de comentário (Utilizar Reviewed e Fixed)
* **Ready to Build** : Tarefas concluídas com **merge na Develop realizado** 
* **Waiting Test** : Build gerada com as tarefas commitadas na develop 
* **In Test** : Testes exploratórios sem realizados na Tarefa/Estória 
* **Ready to Release** : Testes aprovados e Tarefa/Estória pronta para relase e commitados na homolog. 
* **Released**: Tarefas/Estórias na linha Master e versão liberada



