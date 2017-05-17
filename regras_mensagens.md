# Especificações de Regras de Negócio e Mensagens do Sistema 

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

<a name="rng001"/> 
   
### RNG001 - Gerenciar Atendimentos Psicológicos. ([Cdu001](./CdU001-GerenciarAtendimentosPsicologicos))  
O único usuário que pode registrar e visualizar as informações privadas específicas do atendimentos psicológicos é o psicólogo.  
   
<a name="rng002"/> 

### RNG002 - Gerenciar ocorrência. ([Cdu002](./CdU002–GerenciarComentario))  
O ator poderá escrever informações referente a um comentário.        
   
<a name="rng003"/>  

### RNG003 - Incluir pessoas envolvidas. ([Cdu002](./CdU002–GerenciarComentario), [RNG004](#rng004), [RNG002](#rng002))      
O ator poderá acrescentar outros atores envolvidos em um comentário através de etiquetas(Tags).        
   
<a name="rng004"/>  

### RNG004 - Incluir comentário de comentário. ([Cdu002](./CdU002–GerenciarComentario))      
O ator poderá incluir um comentário relativo a outro comentário.       

<a name="rng005"/>  

### RNG005 - Incluir comentário. ([Cdu002](./CdU002–GerenciarComentario), [MSG003](#msg003))      
O ator poderá incluir um comentário referente a um evento ocorrido. 

<a name="rng006"/>  

### RNG006 - Editar comentário é permitido somente ao seu autor.  ([Cdu001](./CdU001-GerenciarAtendimentosPsicologicos), [Cdu002](./CdU002–GerenciarComentario), [MSG003](#msg003))      
Somente o autor de um comentário poderá editar excluir um comentário referente a uma evento ocorrido. 

<a name="rng007"/>  

### RNG007 - Visualizar, editar e excluir registros psicológicos privados são permitido somente ao usuário logado como psicólogo.  ([Cdu001](./CdU001-GerenciarAtendimentosPsicologicos), [MSG003](#msg003))      
Somente o psicólogo poderá editar excluir informações privadas referente a um registro psicológico. 

<a name="rng008"/>

### RNG008 - Ordem de visualização dos alunos frequentes. ([CdU006](./CdU006-GerarRelatorios))
A ordem de visualização dos alunos mais frequentes é do maior número de ocorrências para o menor número.  

<a name="rng009"/>  
   
### RNG009 - Enviar Email Responsável([Cdu004](./CdU004-EnviarEmailResponsavel))    
Ao enviar email o sistema gera um novo evento.          
   
<a name="rng010"/>  

### RNG010 - Listar Historico   
Ao Listar o Historio  do aluno deve ser em ordenado por data decrescente        
   
<a name="rng011"/>  

### RNG011 - Visualizar Ocorrência Completa    
Nas caixas de eventos do histórico caso ocorrência tenha mais que 100 caracteres, deve aparecer um botão para visualizar o restante da informação          
   
<a name="rng012"/>        

### RNG012 - Exibir dados da Pessoa  ([Cdu003](./CdU003-VisualizarPerfil))     
No perfil da Pessoa, caso não haja dados a serem exibidos o espaço deverá ser deixado em branco.   
   
<a name="rng013"/> 
        
### RNG013 - Exibir foto da Pessoa        
No perfil da Pessoa, caso não haja uma foto a ser exibida o espaço deverá ser preenchido com uma figura representando esta situação.       

<a name="rng014"/>

### RNG014 - Exibir Turma Regular ([Cdu003](./CdU003-VisualizarPerfil))
No perfil da pessoa, caso seja estudante do ensino superior é exibido o ano de ingresso e semestre que o aluno está cursando. Caso seja aluno do integrado, deverá aparecer a turma.   

<a name="rng015"/> 

### RNG015 - Exibir Histórico de Saúde ([Cdu003](./CdU003-VisualizarPerfil))
Caso não possua informações sobre a saúde do aluno, deverá ser exibida uma mensagem no perfil ([MSG010](./regras_mensagens#msg010))  

<a name="rng016"/>  

### RNG016 - Exibir informações de contato ([Cdu003](./CdU003-VisualizarPerfil))  

Caso o estudante seja maior de idade, o sistema deverá mostrar os dados de contato do próprio aluno, caso contrário, deverá mostrar os contatos dos responsáveis.  

<a name="rng017"/>  

### RNG017 - Remover comentário é permitido somente ao seu autor.  ([Cdu001](./CdU001-GerenciarAtendimentosPsicologicos),  [Cdu002](./CdU002–GerenciarComentario), [MSG009](#msg009))   
Somente o autor de um comentário poderá excluir um comentário referente a uma evento ocorrido. 

<a name="rng018"/>  

### RNG018 - Editar ator envolvido é permitido somente ao seu autor.  ([Cdu001](./CdU001-GerenciarAtendimentosPsicologicos), [Cdu002](./CdU002–GerenciarComentario))   
Somente o autor de um comentário poderá editar um ator referente a uma evento ocorrido. 

<a name="rng019"/>  

### RNG019 - Remover ator envolvido é permitido somente ao seu autor.  ([Cdu001](./CdU001-GerenciarAtendimentosPsicologicos), [Cdu002](./CdU002–GerenciarComentario), [MSG010](#msg010))   
Somente o autor de um comentário poderá excluir um ator referente a uma evento ocorrido. 

<a name="rng020"/>

### RNG020 - Alunos em ordem alfabética ([CdU005](./CdU005-AcompanharConselhoDeClasse))
O sistema deve mostrar alunos em ordem alfabética

<a name="rng021"/>

### RNG021 - Visualizar nota do próximo aluno ([CdU005](./CdU005-AcompanharConselhoDeClasse))
O sistema deve permitir trocar o aluno passando para o lado

<a name="rng022"/>

### RNG022 - Visualizar notas do trimestre anterior ([CdU005](./CdU005-AcompanharConselhoDeClasse))
O sistema deve permitir trocar o trimestre passando para cima ou para baixo. Deve-se mostrar todos as notas cadastradas para o aluno, não somente as notas do ano atual.

<a name="rng023"/>

### RNG023 - Nenhum aluno cadastrado ([CdU005](./CdU005-AcompanharConselhoDeClasse))
Caso não tenha nenhum aluno cadastrado naquela turma, o sistema deve exibir mensagem ([MSG012](#msg012))

<a name="rng024"/>

### RNG024 - Não há nota para algum trimestre ([CdU005](./CdU005-AcompanharConselhoDeClasse))
Caso não exista nota no trimestre selecionado o sistema deve mostrar somente semestre anterior

<a name="rng025"/>

### RNG025 - Visualização do aluno ([CdU005](./CdU005-AcompanharConselhoDeClasse))
O slide de apresentação de cada aluno deverá mostrar o nome do aluno centralizado, abaixo deverá ter:    
à esquerda a foto do aluno;   
centralizado: o período do conselho de classe, as notas e frequência de cada disciplina;   
à direita:  os comentários cadastrados no conselho de classe para aquele aluno.   

<a name="rng026"/>

### RNG026 - Nota abaixo da média ([CdU005](./CdU005-AcompanharConselhoDeClasse))
Caso a nota do aluno seja abaixo da média (6), o sistema deve mostrar a nota em vermelho. 

<a name="rng027"/>

### RNG027 - Frequência abaixo de 75% ([CdU005](./CdU005-AcompanharConselhoDeClasse))
Caso a frequência do aluno seja abaixo de 75% o sistema deve mostrar a nota em vermelho.

<a name="rng028"/>

### RNG028 - Abrir em nova aba ([CdU005](./CdU005-AcompanharConselhoDeClasse))  
Ao solicitar gerar apresentação da turma, a apresentação deverá abrir em nova aba. 

<a name="rng029"/>

### RNG029 - Não há notas para a turma ([CdU005](./CdU005-AcompanharConselhoDeClasse))  
Caso não exista nenhuma nota cadastrada para a turma deverá ser mostrada uma mensagem. ([MSG013](#msg013))

<a name="rng030"/>

### RNG030 - Ordenação dos trimestres ([CdU005](./CdU005-AcompanharConselhoDeClasse))  
Os trimestres devem ser ordenados para visualização do mais recente ao mais antigo. Sendo que o mais recente é o primeiro a ser visualizado e os outros podendo ser visualizados passando para baixo.

<a name="rng031"/>

### RNG031 - Nota para passar ([CdU005](./CdU005-AcompanharConselhoDeClasse))  
O penúltimo trimestre deve mostrar quanto falta para o aluno passar, e no último trimestre mostrar quanto faltou para passar se o aluno foi reprovado. 

<a name="rng032"/>

### RNG032 - Calculo de média final ([CdU005](./CdU005-AcompanharConselhoDeClasse))  
O cálculo para a média final das notas deve seguir a seguinte fórmula: (3xTRIM1 + 3xTRIM2 + 4XTRIM3)/10

<a name="rng033"/>

### RNG033 - Gerar a Ata do Conselho de Classe ([CdU005](./CdU005-AcompanharConselhoDeClasse))
Ao acompanhar o conselho de classe de uma turma,  o usuário poderá solicitar que o sistema gere a Ata do Conselho de Classe .
 
<a name="rng034"/>

### RNG034 - Informações da ata preenchidas pelo sistema  ([CdU005](./CdU005-AcompanharConselhoDeClasse))
O sistema preencherá automaticamente as informações da ata.

<a name="rng035"/>

### RNG035 - Ordenação da tabela de desempenho exibida na ata ([CdU005](./CdU005-AcompanharConselhoDeClasse))
A tabela de desempenho poderá ser ordenada pelo usuário através dos campos exibidos.

<a name="rng036"/>

### RNG036 - Uma ata parcial por conselho de classe ([CdU005](./CdU005-AcompanharConselhoDeClasse))
Ata parcial é emitida uma a cada conselho de classe.

<a name="rng037"/>

### RNG037 - Uma ata final por ano letivo ([CdU005](./CdU005-AcompanharConselhoDeClasse))
Ata final é emitida somente ao término do ano letivo.

<a name="rng038"/>

### RNG038 - Cursos de nível superior não têm conselho de classe ([CdU005](./CdU005-AcompanharConselhoDeClasse))
Para os cursos de nível superior não se emitem atas de conselho de classe. 

<a name="rng039"/>

### RNG039 - Atas parciais com nota e frequência  ([CdU005](./CdU005-AcompanharConselhoDeClasse))
Ata parcial conterá nota e frequência obtida por cada aluno em cada disciplina.

<a name="rng040"/>

### RNG040 - Atas Finais com resultados por disciplina, frequência final e Status  ([CdU005](./CdU005-AcompanharConselhoDeClasse))
Ata Final conterá resultados Aprovado/Reprovado por disciplina, frequência final e Status do aluno (Aprovado/Reprovado).

<a name="rng041"/>

### RNG041 - Aprovação do aluno: média igual ou superior a 6 e frequência igual ou superior a 75% ([CdU005](./CdU005-AcompanharConselhoDeClasse))
O aluno será aprovado em uma disciplina, se ao final do ano letivo se nela obtiver média superior a 6 e frequência igual ou superior a 75%.

<a name="rng042"/>

### RNG042 -Status "Aprovado": aprovação em todas as disciplinas ([CdU005](./CdU005-AcompanharConselhoDeClasse))
Será considerado status "Aprovado" o aluno que obtiver aprovação em todas as disciplinas.

<a name="rng043"/>

### RNG043 - Impressão da ata do Conselho de Classe ([CdU005](./CdU005-AcompanharConselhoDeClasse))
A ata do Conselho de Classe poderá ser impressa após a sua geração.

<a name="rng044"/>  

### RNG044 - Texto em vermelho para notas abaixo de 6 e status Reprovado ([CdU005](./CdU005-AcompanharConselhoDeClasse)), ([MSG017](./regras_mensagens#msg017))    
Notas abaixo de 6 ou status Reprovado terão texto colorido em vermelho

<a name="rng045"/>

### RNG045 - A data final anterior a data inicial ([CdU006](./CdU006-GerarRelatorios))
O ator não consegue selecionar a data final anterior a data inicial para fazer a filtragem.  

<a name="rng046"/>

### RNG046 - A seleção pode ser feita em quatro itens. ([CdU006](./CdU006-GerarRelatorios))
O ator pode selecionar o setor em CAE, Pedagógico, Pisicológico ou Todos.  

<a name="rng047"/>

### RNG047 - Listagem de informação. ([CdU006](./CdU006-GerarRelatorios))
O sistema lista a informação de dez em dez linhas.  

<a name="rng048"/>

### RNG048 - Listagem de informação acima de dez linhas. ([CdU006](./CdU006-GerarRelatorios))
Acima de dez linhas o sistema cria novas páginas de dez em dez linhas.  

<a name="rng049"/>

### RNG049 - Listagem de informação de acordo com a seleção. ([CdU006](./CdU006-GerarRelatorios))
A listagem de informações será de acordo com o período de data e setor selecionado.  

<a name="rng050"/>

### RNG050 - Listagem padrão (default) ([CdU006](./CdU006-GerarRelatorios))
O sistema inicialmente irá listar a data inicial como o primeiro dia do ano corrente até o dia atual e todos os setores.  

<a name="rng051"/>

### RNG051 - Ordenação de colunas. ([CdU006](./CdU006-GerarRelatorios))
O ator pode ordenar o valor de cada coluna individualmente por ordem crescente ou decrescente.   

<a name="rng052"/>
  
### RNG052 - Validar na hora de importar se o Aluno Pertence a Turma. ([CdU0010](./CdU0010-ImportarDesempenhodeTurma))
O Ator Solicita importa o arquivo, sistema de validar se o aluno pertence a turma.   

<a name="rng053"/>

### RNG053 - Só deve aparecer o combo box de Trimestre  para Turmas do Integrado ou EJA. ([CdU0010](./CdU0010-ImportarDesempenhodeTurma))
O Ator Solicita  visualizar a turma sistema deve mostrar ou esconder combo box de selecionar trimestre.   

<a name="rng054"/>

### RNG054 - Sistema deve validar na importação se o aluno existe. ([CdU0010](./CdU0010-ImportarDesempenhodeTurma))
O Ator Solicita importar a planilha, Sistema deve validar se o aluno existe.   
  
<a name="rng055"/>

### RNG055 - Sistema deve validar se já tem registros para o trimestre. ([CdU0010](./CdU0010-ImportarDesempenhodeTurma))
O Ator Solicita importar a planilha, Sistema deve validar se já existe registro para o trimestre e ano, sistema deve atualizar ao invés de inserir.

<a name="rng056"/>

### RNG056 - Sistema deve validar se a disciplina existe antes de importar. ([CdU0010](./CdU0010-ImportarDesempenhodeTurma))
O Ator Solicita importar a planilha, Sistema deve validar disciplina antes de vincular nota.

<a name="rng057"/>

### RNG057 - Sistema deve mostrar mensagem de sucesso depois da importação da planilha de desempenho. ([CdU0010](./CdU0010-ImportarDesempenhodeTurma))
O Ator Solicita importar a planilha, sistema realiza a importação e exibe o alerta.   
  
<a name="rng058"/>

### RNG058 - Estudante não pode exercer mais de uma atividade extraclasse remunerada do mesmo tipo simultaneamente ([CdU007](./CdU007-GerenciarAtividadesExtraclasse))  
O sistema deve verificar se o estudante já possui uma atividade extraclasse remunerada (Bolsa) em andamento e não deve permitir a inclusão de uma nova atividade extraclasse remunerada do mesmo tipo de vínculo e notificar o usuário sobre essa condição.([MSG021](#msg021))    

<a name="rng059"/>

### RNG059 - Não é desejável que o estudante exerça mais de uma atividade extraclasse remunerada  simultaneamente ([CdU007](./CdU007-GerenciarAtividadesExtraclasse))     
O sistema deve verificar se o estudante já possui uma atividade extraclasse remunerada (Bolsa) em andamento antes de permitir a inclusão de uma atividade extraclasse remunerada e emitir um alerta ao usuário sobre essa condição. Mesmo que o estudante já possua uma atividade extraclasse remunerada em andamento, ainda será possível incluir novas atividades desde que seja de outro tipo de vínculo.([MSG022](#msg022))       

<a name="rng060"/>

### RNG060 - Atividades extra classe não devem exceder limite de 20 horas semanais.([CdU007](./CdU007-GerenciarAtividadesExtraclasse))     
A soma de todas as atividades extra classe de um aluno não deve exceder 20 horas semanais.  
 
<a name="rng061"/>

### RNG061 - Um aluno pode exercer mais de uma atividade extraclasse  simultaneamente ([CdU007](./CdU007-GerenciarAtividadesExtraclasse))      
É permitido, a um aluno, exercer simultaneamente mais de uma atividade extraclasse desde que ano máximo uma de cada tipo de vínculo seja remunerada.   

  
## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

<a name="msg001"/>  

### MSG001:  
Você tem certeza que deseja excluir ? (**Alerta.**)  

<a name="msg002"/> 

### MSG002:  
Não existe um perfil cadastrado para o termo pesquisado, por favor tente novamente. (**Notificação**)  

<a name="msg003"/>  

### MSG003:  
Campo colorido em vermelho(Danger Modal). (**Notificação**) ([RNG005](./regras_mensagens/#rng005))  
<a name="msg004"/>  

### MSG004:  
Falha na conexão com o Banco de Dados. Tente novamente mais tarde ou verifique a sua conexão com a internet.(**Erro**)   
<a name="msg005"/>  

### MSG005:  
Email Enviado. (**Notificação**)   
<a name="msg006"/>  

### MSG006:  
Deseja Cancelar o envio. (**Alerta**)  
<a name="msg007"/> 

### MSG007:  
Email Salvo em Rascunho. (**Notificação**)  
<a name="msg008"/> 

### MSG008:  
O tamanho máximo do campo foi excedido. (**Notificação**)   
<a name="msg009"/> 

### MSG009:  
Excluído! Comentário excluído com sucesso!(**Notificação**)    
<a name="msg010"/>

### MSG010:
Nada consta (**Notificação**)   

<a name="msg011"/>

### MSG011:
Ator removido com sucesso! (**Notificação**) 

<a name="msg012"/>

### MSG012
Não há alunos cadastrados nesta turma. (**Notificação**)

<a name="msg013"/>

### MSG013
Não há notas cadastradas para esta turma. (**Notificação**)    

<a name="msg015"/>   

### MSG015
A seleção da filtragem não retornou nenhuma informação. (**Notificação**)

<a name="msg016"/>   

### MSG016
Texto da ata. (**Notificação**)   
Aos (data completa por extenso) reuniram-se no IFRS – Campus Canoas os professores do Curso (nome do curso), a coordenação do Curso (nome da coordenação do curo), a Coordenação de Ensino e a Equipe de Assistência ao Educando, a fim de realizar o conselho de classe do (ordem do trimestre por extenso) trimestre. Foram registradas das seguintes informações no momento do pré-conselho: "(Registro do pré-conselho)". Os seguintes registros foram feitos durante o conselho de classe: "(Registro do conselho)". Nada mais havendo a constar, eu, (nome do coordenador de curso) encerro a presente ata, assinada por mim e pelos demais presentes.


<a name="msg017"/>  

### MSG017:  
Texto colorido em vermelho(Danger Modal). (**Notificação**) ([RNG044](./regras_mensagens/#rng044))    

<a name="msg018"/>    

### MSG018     
Confirma descartar as alterações? (**Notificação**)

<a name="msg019"/>

### MSG019     
Erro ao realizar a importação da planilha desempenho (**Error**)

<a name="msg020"/>

### MSG020     
Planilha de desempenho importado com sucesso  (**Notificação**)

<a name="msg021"/>

### MSG021  
Não é possível cadastrar atividade. O aluno {1} já possui bolsa de {2} em andamento (**Erro**)         

<a name="msg022"/>

### MSG022  
O aluno {1} já possui bolsa em andamento. Confirma a inclusão mesmo assim? (**Notificação**)       

<a name="msg023"/>

### MSG023   
Número máximo de horas semanais de atividades excedido para o aluno {1}. Confirma a inclusão mesmo assim? (**Notificação**)     

    