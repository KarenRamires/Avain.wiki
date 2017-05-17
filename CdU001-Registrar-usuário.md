# CdU001 -  Registrar usuário

**Resumo**: Este caso de uso tem como objetivo manter registro dos atendimentos do psicólogo, exibindo informações relacionadas aos Aspectos Familiares e de Saúde, permitindo ao psicólogo registrar e acompanhar o desenvolvimento dos atendimentos. Tais informações deverão se encontrar em uma área privada para acesso apenas pelo Psicólogo.   

**Tipo**: Concreto   
**Ator**:  
 - *Primário*: Psicólogo   

## Fluxo Principal de Eventos:

P1. O ator, ao visualizar o perfil de um aluno  ([IV002-PrototTelaPsico.png](https://github.com/rodrigonoll/aluno/blob/master/src/main/resources/static/photos/PrototTelaPsico.png), [RNG001](https://github.com/rodrigonoll/aluno/wiki/regras_mensagens#rng001))   preenche os campos apresentados na tela, e solicita salvar comentário com pessoas envolvidas e detalhes do atendimento psicológico.   

P2. O sistema salva as informações e exibe na timeline o registro de atendimento psicológico.

## Fluxos Alternativos:  

<a name="a1"/>

### A1. Edição de atendimento psicológico   

A1.1. O ator, ao visualizar o perfil de um aluno em P1, e havendo registros de atendimento psicológico anteriores,  solicita editar um registro de atendimento .   

A1.2. O sistema habilita a edição das informações de registro de atendimento psicológico.   

A1.3. O ator altera algum/alguns campos do atendimento psicológico exibido e solicita salvar.   

A1.4. O sistema atualiza os campos que sofreram alteração e sua visualização na timeline.   

<a name="a2"/>

### A2. Exclusão de atendimento psicológico   

A2.1. O ator, ao visualizar o perfil de um aluno em P1, e havendo registros de atendimento psicológico anteriores,  solicita excluir um registro de atendimento.   

A2.2. O sistema apresenta mensagem ([MSG001](https://github.com/rodrigonoll/aluno/wiki/regras_mensagens#msg001)) solicitando confirmação do usuário para excluir as informações de registro de atendimento psicológico.   

A2.3. O ator confirma a exclusão.   

A2.4. O sistema apresenta mensagem ([MSG009](https://github.com/rodrigonoll/aluno/wiki/regras_mensagens#msg009)) confirmando a exclusão com sucesso e torna inativo o registro em questão.   


## Fluxos de Exceção:  

<a name="e1"/>

### E1. Registro de atendimento psicológico com campo obrigatório vazio.   
E1.1. Em P1, o usuário solicita salvar um registro de atendimento, com campo obrigatório vazio.   

E1.2. O sistema alerta com cor chamativa o campo obrigatório vazio, não salva as informações nem exibe na timeline o registro de atendimento psicológico. 

<a name="e2"/>

### E2. Alteração de registro de atendimento psicológico com campo obrigatório vazio.   

E1.1. Em A1.3, o usuário solicita salvar um registro de atendimento, com campo obrigatório vazio.   

E1.2. O sistema alerta com cor chamativa o campo obrigatório vazio, não salva as informações nem exibe na timeline a alteração feita pelo usuário. 

<a name="e3"/>

### E3. Alteração de registro de atendimento psicológico com campo obrigatório vazio.   

E3.1. Após A2.2. O ator solicita cancelar a exclusão.   

E3.2. O sistema cancela a exclusão voltando a exibir o perfil do aluno.   
