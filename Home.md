#Como simular ou trabalhar no modo Scrum/Kanban utilizando o Github.
##Procedimentos
Cada issue (Github) é uma história (Scrum), algo a ser feito. E cada marco Milestone (Github) é uma Sprint (Scrum).

O backlog (scrum) tanto do produto quanto das sprints (scrum) são representados por milestones(Github). 

Aqui é onde entra uma dificuldade visual para se trabalhar Kanban no Github, pois o certo seria separar em colunas e linhas de acordo com o **andamento** das atividades e suas **prioridades**, mas no Github temos apenas a separação por marcos "milestones" e etiquetas "labels". Assim definiremos colunas por etiquetas "labels" bem como definiremos as linhas de prioridades também por etiquetas.

Assim é necessário "etiquetar" uma issue (ou história Scrum) com mais de uma etiqueta, para dizer em que coluna está e qual é a sua prioridade, sendo três prioridades típicas: **verde - normal, amarelo - média, vermelho - alta**. E as **colunas** mais comuns que definirei com cores quaisquer são: 

* ![#bdb76b](https://placehold.co/15x15/bdb76b/bdb76b.png) Dark Khaki (#bdb76b) - a fazer (deve estar associada a um milestone Backlog da Sprint), 
* ![#6b8e23](https://placehold.co/15x15/6b8e23/6b8e23.png) Olive Drab (#6b8e23) - em progresso (o programador ao pegar uma issue deve retirar a etiqueta **a fazer** e substituir por esta), 
* ![#ff1493](https://placehold.co/15x15/ff1493/ff1493.png) Deep Pink (#ff1493) - em teste (o testador ao pegar uma issue deve retirar a etiqueta **em progresso** e substituir por esta), 
* ![#7fff00](https://placehold.co/15x15/7fff00/7fff00.png) Chartreuse (#7fff00) - feito (o programador ao pegar uma issue deve retirar a etiqueta **anterior** e substituir por esta), além de fechar a issue se já estiver "commitada" no branch master. 

O nome dessas colunas em inglês seriam: **to do, wip - work in progress, testing, done**. 

Em um sistema Kanban o papel onde se escreve a história também tem uma cor, por enquanto, adotei duas cores apenas:

* ![#f5f5f5](https://placehold.co/15x15/f5f5f5/f5f5f5.png) White Smoke (#f5f5f5) - planejada, 
* ![#1e90ff](https://placehold.co/15x15/1e90ff/1e90ff.png) Dodger Blue (#1e90ff) - nova não planejada (entrou durante o andamento do projeto).

Assim uma _issue_ planejada também receberá a _label_ *planejada* e se durante o projeto surgirem novas então ganha a etiqueta *nova não planejada*.

As prioridades são: 
* ![#e11d21](https://placehold.co/15x15/e11d21/e11d21.png) Vermelho (#e11d21) - Prioridade Alta, 
* ![#fbca04](https://placehold.co/15x15/fbca04/fbca04.png) Amarelo (#fbca04) - Prioridade Média, 
* ![#009800](https://placehold.co/15x15/009800/009800.png) Verde (#009800)- Prioridade Normal.

No sistema Kanban a prioridade indica a linha que vai cada uma das histórias, ou seja, prioridades altas vão em cima e prioridades baixas vão nas linhas de baixo. Lembre-se de visualizar o quadro Kanban mentalmente, colunas e linhas.

### Milestone Backlog do Produto
Toda nova issue deve ser adicionada a este **milestone**, se quiser pode colocar uma data de previsão de término. Quando finalizar o backlog, o projeto estará concluído.

Também deve-se criar uma **issue **chamada de "**Backlog do Produto**", isso mesmo, o mesmo nome. 

Essa issue só será finalizada quando não houver mais nenhuma issue no backlog do produto e todas as demais issues estiverem como **prontas**. Isso porque, quando a issue mudar de milestone sair do **backlog do produto** e ir para o **backlog da sprint**, ainda assim restará a issue backlog do produto, indicando que o produto ainda não está pronto.

### Milestone Backlog da Sprint N
> O Backlog da Sprint é um conjunto de itens do Backlog do Produto selecionados para a Sprint, juntamente com o plano para entregar o incremento do produto e atingir o objetivo da Sprint. O Backlog da Sprint é a previsão do Time de Desenvolvimento sobre qual funcionalidade estará no próximo incremento e sobre o trabalho necessário para entregar essa funcionalidade em um incremento “Pronto”. 

Acessado em 18/07/2014: [Guia do Scrum](https://www.scrum.org/Portals/0/Documents/Scrum%20Guides/2013/Scrum-Guide-Portuguese-BR.pdf)

Essa definição é do Scrum Guide, mas para simplificar, essa será a sprint N e vai gerar uma **release (tag)** quando estiver pronta, as issues devem ser removidas do Backlog do Produto e alocadas aqui neste Milestone. Se quiser pode determinar a data de término prevista.

Gerar quantos Milestones com o nome de Backlog da Sprint "tal" desejar.
Por exemplo: Backlog da Sprint Layout do Site. Backlog da Sprint criação do Banco de dados. Backlog da Sprint Gerenciador de usuários.

Também criar uma issue chamada Backlog da Sprint N e só finalizá-la ao término da sprint.
