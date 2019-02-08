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


### INCREMENTO - O QUE FOI PRONTO NA SPRINT
  
# Reveiw 🎁

*Data de realização:  08 de fevereiro de 2019*

### Participantes
* Maerbison
* Diogo
* Malkes
* Daivid
* Yara
* Diego
* Leticia
* Alex
* Felipe Trevian 
* Yasmim 

### Pontos levantados e incluidos no Backlog do Produto 
1. Mensagem para add jogo está com ilustração cortada quando o teclado sobe #163
2. Tela não scrolla com o tamanho do título adicionado #162
3. Na adição de um jogo, e ao deixar o app em background, não mantém o estado #159
4. Filtro local sem paginação #160
5. Logout #161
6. Caracteres especiais #150
7. Abrir search quando clicar label #151
8. Ancora do float action button #152
9. Cache (melhoria) #154
10. Mínimo de caracteres autocomplete #153
11. Filtro por default com todas plataformas #149
12. Feedback e-mail de erro #148
13. BG c/ alfa 0.1 #155
14. Ícone não está proporcional ao tamanho do texto (?) #156
15. Área de toque da seta na tela de biblioteca #157
16. Não carregar a aba novamente se a mesma já estiver selecionada na Home (Bottombar) #158

# Retrospectiva 🙂😐🙁

*Data de realização:  08 de fevereiro de 2019*

### Participantes
* Maerbison
* Diogo
* Malkes
* Daivid
* Yara
* Leticia
* Alex
* Felipe Trevian 
 

### AÇÕES DE MELHORIA DEFINIDAS NA SPRINT ANTERIOR (SPRINT 02)

* Melhorar o fluxo para garantir a entrega de valor mais cedo - Time Scrum 👍
* Melhorar escrita de testes (Instr.s e Unitários) com base no conhecimento adquirido na sprint anterior - Time Dev.👍 
* Rodar mais Sprints com o Kudo- box, desta vez com maior entendimento do time - Time Scrum 👍
* Rodar mais Sprints com o Lego : Como você se sentiu durante a Sprint, desta vez com maior entendimento do time - Time Scrum 👍


## **DINÂMICA**: Celebration Grid

### Erros
**Sucesso**
* TimeBox 

**Falha**
* Foco durante reuniões 

### Experimentos (Aprendizado)

**Sucesso**
* Discurssão técnica sobre a Tela de Biblioteca
* Divisão de branchs 
* Escrita de testes (Instr.s e Unitários)
* Estratégia de divisão das estórias com sentido de fluxo único. 

**Falha**

* Libs de Paginação 

### Práticas 

**Sucesso**
* kanban com fluxo estabelecido 
* PO revisar as estórias com ajuda da SM 
* Maior participação da Designer na daily
* Doces na Retrô 
* Dinâmica do Moving Motivator 
* Dinâmica dos Legos
* Kudo Box
* Gravação do vídeo sobre o projeto 

**Falha**
* Quebra da estória de biblioteca

### AÇÕES DE MELHORIA PARA PRÓXIMA SPRINT

1. Melhorar a quebra e entendimento de estórias (Utilizar o gráfico de Complexidade e Incerteza)
2. Na planning ou refinamento, pontuar cenários de testes 
3. Questionar mais sobre a usabilidade do produto 


### PONTOS RESOLVIDOS x PONTOS PLANEJADOS

8  X	29

## Débitos Técnicos - (à analisar) 👨‍💻
* Logout
* Testes para a tela de Filtro 
* Tratar o caso de bloqueio de porta do GitHub


