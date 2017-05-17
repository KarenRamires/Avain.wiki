# Documento de Visão  
  
## 1. Objetivo  
_O propósito deste documento é coletar, analisar e definir as necessidades de alto-nível e características do sistema, focando nas potencialidades requeridas pelos afetados e usuários-alvo, e como estes requisitos foram abordados no sistema.
A visão do sistema documenta o ambiente geral de processos desenvolvidos para o sistema, fornecendo a todos os envolvidos uma descrição compreensível deste e suas macro-funcionalidades.
O Documento de Visão documenta as necessidades e funcionalidades do sistema_  

## 2. Descrição do Problema  
 - O problema de coletar informações do desempenho de crianças da educação infantil nas atividades realizadas durante o ano letivo para através desses registros produzir o parecer descritivo.  
 - Afeta a professores de educação infantil, e seu impacto é a dificuldade em manter os registros diarios atualizados com as atividades desenvolvidas.  
 - Uma solução de sucesso seria o desenvolvimento de um sistema para registrar as informações cotidianamente oportunizando a geração de dados estatísticos sobre os mesmos e assim ser realizadas consultas que permitam acompanhar o desenvolvimento desses estudantes.



## 3. Definição das Partes Interessadas  

### Cliente  

 1. **Nome**: _Usuário comum_  
   - **Descrição**: _Professores de Educação infantil._  
   - **Responsabilidades**: _???._ 

### Time de Desenvolvimento

 1. **Nome**: _Karen Ramires_  
   - **Descrição**: _Aluna da disciplina de Laboratório de Desenvolvimento de Software do Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas do primeiro semestre de 2017._  
   - **Responsabilidades**: _Karen Ramires será responsável por gerenciar o projeto, executar a análise, o desenvolvimento, testes, implementação e correções do sistema_   


## 4. Descrição do Produto  
 - Para Professores de Educação infantil 
 Que necessitam de um produto destinado ao gerenciamento do desempenho dos seus alunos em cada atividade realizada em sala de aula  
 - Aplicativo para avaliação infantil Avain  
 - É um sistema de informação de registro das atividades realizadas e do desempenho de cada aluno  
 - Que tem como principal benefício oferecer recursos para gerenciar as atividades específicas realizada em sala;  
Isto é, comparado aos outros produtos, essa solução atenderá necessidades próprias e distintas, permitindo uma melhor atuação no acompanhamento e na avaliação de programas, projetos e ações que envolvam a atenção educacional, enquanto outros sistemas tratariam tais temas de modo superficial e não específico, deixando de suprir as demandas que o setor necessita.
 - Ao contrário de outros softwares, como SophiA Gestão Escolar, que são destinados à administração escolar com foco em aspectos financeiros e processos administrativos, sem dar grande atenção às questões pedagógicas. 
 - Nosso produto se distingue dos demais por ser desenvolvido com aprofundamento no aspecto de acompanhamento, especificamente, dessas necessidades, relacionadas à educação infantil._

## 5. Necessidades e Funcionalidades do Produto  

### 1. Registrar e manter usuário   
 - **Benefício**: Critico 
 - **Funcionalidades**:  
    1. Cadastrar Usuário
       - Usuário realiza cadastro no sistema;  
    2. Manter dados pessoais do Usuário  
       - Usuário mantém seus dados pessoais atualizados no sistema; 

#### 2. Registrar e manter alunos e atividades de rotina   
 - **Benefício**: Critico 
 - **Funcionalidades**:  
    1. Registrar turma e alunos no sistema  
       - Usuário realiza o cadastro da turma e de alunos no sistema  
    2. Manter dados de turma e alunos  
       - Usuário mantém de turma e alunos atualizados no sistema; 

### 3. Registrar atividades e rotina
 - **Benefício**: Critico 
 - **Funcionalidades**:  
    1. Registrar atividade  
       - Usuário realiza o cadastro de atividades no sistema  
    2. Registrar rotina
       - Usuário realiza o cadastro rotina no sistema  

### 4. Coletar informações de desempenho da turma e aluno  
 - **Benefício**: Critico 
 - **Funcionalidades**:  
    1. Registrar desempenho da turma  
       - Usuário realiza o registro do desempenho da turma na atividade realizada no sistema  
    2. Registrar desempenho da aluno  
       - Usuário realiza o registro do desempenho da aluno na atividade realizada no sistema 

### 5. Gerar um relatório da turma e alunos.   
 - **Benefício**: Critico 
 - **Funcionalidades**:  
    1. Gerar relatório da turma  
       - O sistema gera relatório da turma com base nas informações armazenadas   
    2. Gerar relatório da alunos  
       - O sistema gera relatório do aluno com base nas informações armazenadas


## 6. Proposta de Solução Tecnológica Escolhida  
<sub> _Fornece uma declaração de alto nível sobre as tecnologias envolvidas no projeto, incluindo Hardware, Software, Rede, etc._ </sub>  
### Hardware
Computador desktop ou notebook com:
- Processador: Core i3 2.30 Ghz ou superior
- Tela de 14" ou acima com resolução a partir de 1024 x 768
- Memória RAM de 4GB 
- HD a partir de 500GB 
- Placa de vídeo integrada
- Placa de rede / wireless;  
Impressora multifunctional laser

### Software
- Sistema Operacional: Windows 7 ou versões mais recentes;
- Pacote Microsoft Office 2010
- Navegador: Chrome ou Firefox

### Rede
- Internet: banda de transmissão da rede no mínimo, 2 Mbps para download e 700KBps para upload. 
É desejável uma política de controle de acesso através de login e senha.
- Roteador: possuir as seguintes funcionalidades: DHCP, Firewall, DNS, Proxy, conectividade Wireless e ser compatível com arquitetura ethernet.
- Wireless chave de segurança para acesso a rede, WPA2-TKIP.
- Firewall: permitir a conexão na porta 80 do servidor 
- Proxy: permitir o acesso e a troca de informações livres (download e upload) entre as máquinas de sua rede e o endereço URL do servidor.
- Navegador: utilizar o protocolo HTTP, sendo desejável que o URL do sistema esteja cadastrado como
site confiável.

## 7. Restrições  
Sistema será suportado  pelos navegadores Firefox, Chrome e Internet Explorer 8.

Sistema necessita da Jre 1.8 para realizar o deploy em ambiente de produção e de desenvolvimento.

Necessita ter Spring Framework para funcionar o sistema.

Sistema comporta dispositivos com diferentes tamanhos de tela.

