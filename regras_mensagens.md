# Especificações de Regras de Negócio e Mensagens do Sistema 

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

<a name="rng001"/> 
   
### RNG001 - Modelo 1. ([Cdu001](./CdU001-Modelo1))  
Descrição de Modelo 1.  
   
<a name="rng002"/> 

### RNG002 - Modelo 2. ([Cdu002](./CdU002–Modelo2))  
Descrição de Modelo 2.        
   
   

  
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
Número máximo de horas semanais de atividades excedido para o aluno {1}. Confirma a inclusão mesmo assim? (**Notificação**)  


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



    