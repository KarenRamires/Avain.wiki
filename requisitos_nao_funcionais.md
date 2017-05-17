#Requisitos Não Funcionais

## 1. Usabilidade  
<sub> _Defina aqui os requisitos de qualidade como a facilidade de uso, facilidade de aprendizagem, padrões de usabilidade e localização._ </sub>  

### 1.1. (RNF001) Padrão nos Navegadores   
O sistema deverá ter o mesmo padrão nos navegadores Google Chrome e Internet Explorer, ou seja, ele deve funcionar da mesma forma seja qual for o navegador.   

### 1.2. (RNF002) Teclas para Atalho   
Deve ser possível utilizar teclas de atalho para realizar atividades no sistema.   

## 2. Confiabilidade   
<sub> _Defina aqui como o produto ou sistema se comportará em situações de estresse ou adversas. Defina os níveis de aceitação e como eles serão medidos e avaliados. Tópicos sugeridos são disponibilidade,  frequência de falhas e recuperação._ </sub>  

### 2.1 (RNF003) Disponibilidade de 95% ao dia   
O sistema deve ficar indisponível no máximo uma hora por dia, fora de horário comercial, para possíveis manutenções, aprimoramentos, em caso de algum acontecimento excepcional como, por exemplo, problema de rede, que deve ser corrigido o problema o mais rápido possível.   

### 2.1 (RNF004) Backup   
O banco de dados deve realizar um backup completo do sistema diariamente para evitar perdas de dados.   

## 3. Performance  
<sub> _Defina aqui como o produto ou sistema se comportará em situações de estresse ou adversas. Defina os níveis de aceitação e como eles serão medidos e avaliados. Tópicos sugeridos são disponibilidade,  frequência de falhas e recuperação._ </sub>  

### 3.1 (RNF005) Tempo de resposta
O sistema deve responder a uma solicitação do usuário em menos de 3 segundos, seja qual for a solicitação.   

### 3.2 (RNF006) Inicialização
A inicialização do sistema após o login do usuário deve ser realizada em no máximo 5 segundos.   

## 4. Suportabilidade   
<sub> _Defina aqui a suportabilidade e manutenibilidade do sistema como a adaptação e evolução, compatibilidade, configurações e escalabilidade. Inclua também os requisitos referentes a instalação, nível de suporte e manutenção._ </sub>  

### 4.1 (RNF007) Linguagem   
O sistema deve ser desenvolvido em linguagem Java.   

### 4.2 (RNF008) Manutenção   
O sistema deve permitir manutenção para correção de defeitos e/ou acréscimo de funcionalidades, ficando dentro do tempo previsto de indisponibilidade estabelecido nos requisitos.   

## 5. Interfaces com Usuário   
<sub> _Defina aqui os requisitos referentes a interface com o usuário. Considere as demandas do cliente quanto ao padrão visual a ser adotado através da definição de estilo, cores, grau de interação, etc._ </sub>  

### 5.1 (RNF009)    

## 6. Padrão de Navegação e Leiaute   
<sub> _Defina aqui como as grandes áreas do sistema devem se relacionar e se agrupar._ </sub>  

### 6.1 (RNF010) Navegação em abas   
O sistema deve apresentar as ações e funcionalidades em abas na mesma janela, facilitando a utilização do usuário que pretende realizar mais de uma tarefa.   

## 7. Consistência das Interfaces com Usuário   
<sub> _Defina aqui como habilitar os usuários a predizer o que irá acontecer através da definição de controle de navegação, tamanhos e formatos das telas, locais para entrada e apresentação de dados, etc._ </sub>  

### 7.1 (RNF011) Recursos Visuais   
O sistema deve utilizar recursos visuais como, por exemplo, ícones com imagens que facilitam a visualização da ação que o ícone representa, auxiliando os principiantes.   

## 8. Interfaces com Sistemas Externos   
<sub> _Defina aqui se existem sistemas externos no qual o sistema em desenvolvimento deve se comunicar. Inclua as restrições entre estes sistemas como o formato em que os dados serão transportados de um para outro, a definição do protocolo de comunicação, etc. Defina aqui a interface que cada sistema irá fornecer (formato de dados)._ </sub>  

### 8.1 (RNF012) Importação   
O sistema deve permitir o recebimento de dados provenientes do sistema que atualmente gerencia dados de alunos bolsistas, monitores.   

### 8.2 (RNF013) Exportação   
O sistema deve permitir que dados gerados de relatórios do sistema possam ser exportados.   

## 9. Interfaces de Hardware
<sub> _Defina aqui se existe alguma interface de hardware necessária para o sistema, incluindo a estrutura lógica local, endereços físicos, comportamento esperado, etc._ </sub>  

### 9.1 (RNF013) Hardware   
O sistema deve funcionar com excelente qualidade em um computador de 4GB de memória RAM HD, 500GB, processador Intel core i5 com a necessidade de rede banda larga de no mínimo 5 Gbps e estável e S.O Windows 7 ou superior.   

## 10. Interfaces de Comunicação   
<sub> _Descreva aqui qualquer interface de comunicação com outros sistemas como LAN (Local Area Network), dispositivos de serviços remotos, etc._ </sub>  

### 10.1 (RNF014) Comunicação   
O sistema utiliza o protocolo HTTP para comunicação sendo acessado pelos navegadores utilizando rede Ethernet TCP/IP com banda larga estável.   

## 11. Licenciamento   
<sub> _Defina aqui as condições de licenciamento e distribuição do sistema ou outras restrições que o software deva exibir._ </sub>  
### 11.1 (RNF015) Licença   
Este sistema possui licença que deve ser adquirida mediante os criadores que detêm os direitos autorais do software.   

## 12. Legal   
<sub> _Defina aqui todas as restrições legais, garantias, declarações de propriedades e patentes, marcas registradas, logos ou questões de adequações que o software deve possuir._ </sub>  
### 12.1 (RNF016) Normas   
O sistema deverá atender às normas legais e leis para o desenvolvimento de um software legal e ético com todos os direitos reservados.   

## 13. Padrões   
<sub> _Defina aqui os padrões e referências  aplicáveis ao sistema em desenvolvimento. Por exemplo, defina aqui as restrições legais (legislação trabalhista, por exemplo), regulatórias, padrões da indústria para usabilidade, interoperabilidade, internacionalização, operacionalização, instruções normativas, etc._ </sub>  

### 13.1 (RNF017) Padrão   
O sistema deve seguir o padrão IEEE1219 que diz respeito à manutenibilidade do software para correção de falhas e melhorar o desempenho.   

## 14. Documentação do sistema   
<sub> _Defina aqui os requisitos para a documentação online do sistema, sistemas de ajuda e sobre o sistema, novidades, etc. Defina o que é esperado de documentação e quem será responsável por cria-la._ </sub>  

### 14.1 (RNF018) Manual   
O sistema deve possuir um manual online criado pelos desenvolvedores com telas facilitando o entendimento das funcionalidades por parte do usuário.   

### 14.2 (RNF019) Suporte   
O sistema deve ter uma base de conhecimento online além do manual, com perguntas frequentes a respeito das dúvidas mais comuns facilitando o entendimento do sistema.

