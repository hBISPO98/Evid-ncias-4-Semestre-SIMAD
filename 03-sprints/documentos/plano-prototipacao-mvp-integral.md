# SPRINT 01 - MVP - SIMAD.docx

> Reprodução pública de todo o texto extraído do documento acadêmico, em sequência de páginas. Matrículas e dados de contato foram ocultados. Elementos gráficos complexos e diagramação original podem diferir do PDF. O PDF original permanece sob guarda acadêmica.



---

### Página 1 de 14


INSTITUTO FEDERAL DE EDUCAÇÃO, CIÊNCIA E TECNOLOGIA DE
                 SÃO PAULO – CÂMPUS PIRITUBA




                     PROJETO DE EXTENSÃO 3




PLANO DE PROTOTIPAÇÃO E VALIDAÇÃO DO SISTEMA SIMAD
Sistema Integrado de Monitoramento e Alerta de Desastres de Campo Limpo
                               Paulista




                            SÃO PAULO
                                 2026


---

### Página 2 de 14


                     JEYSON CÂNDIDO ALVES
                LETÍCIA BRONDI CARVALHEIRO
                 MARIA CLARA FERREIRA LIMA
              HIANDRA EVELLYN FERREIRA BISPO
              TAÍSSA DE PIERI RIBEIRO DE SOUZA




PLANO DE PROTOTIPAÇÃO E VALIDAÇÃO DO SISTEMA SIMAD
Sistema Integrado de Monitoramento e Alerta de Desastres de Campo Limpo
                               Paulista




                                   Relatório técnico de projeto de
                                   extensão elaborado no âmbito da
                                   disciplina de Projeto de Extensão 3,
                                   do     curso     de        Análise     e
                                   Desenvolvimento de Sistemas, como
                                   parte dos requisitos para obtenção do
                                   título de Tecnólogo em Análise e
                                   Desenvolvimento de Sistemas, no
                                   Instituto   Federal   de     Educação,
                                   Ciência e Tecnologia de São Paulo –
                                   Campus Pirituba, sob orientação da
                                   Prof.ª Luiz Albano.




SUMÁRIO


---

### Página 3 de 14


SUMÁRIO.............................................................................................................................................................
1. INTRODUÇÃO.................................................................................................................................................
2. DEFINIÇÃO DO MVP (Produto Mínimo Viável)...........................................................................................
3. FUNCIONALIDADES ESSENCIAIS.............................................................................................................
4. HIPÓTESE DE PESQUISA E OBJETIVOS DE VALIDAÇÃO....................................................................
5. DELIMITAÇÃO DO ESCOPO (Funcionalidades fora do MVP)....................................................................
6. PLANEJAMENTO DOS CICLOS DE DESENVOLVIMENTO....................................................................
7. DISTRIBUIÇÃO DAS RESPONSABILIDADES...........................................................................................
8. FERRAMENTAS E TECNOLOGIAS.............................................................................................................
9. ESTRATÉGIA DE AVALIAÇÃO DO PROTÓTIPO.........................................................................................
10. MÉTRICA DE SUCESSO.............................................................................................................................
11. CONSIDERAÇÕES FINAIS.........................................................................................................................
12. REFERÊNCIAS…………………………………………………………………………………14


---

### Página 4 de 14


1. INTRODUÇÃO



O presente plano de prototipação tem como objetivo estruturar o desenvolvimento e a
validação do sistema SIMAD (Sistema Integrado de Monitoramento e Alerta de Desastres),
concebido para apoiar o registro, acompanhamento e gestão de ocorrências relacionadas a
eventos adversos, com foco na atuação da Defesa Civil.

A proposta fundamenta-se na abordagem de desenvolvimento iterativo, por meio da
construção de um Produto Mínimo Viável (MVP), permitindo validar hipóteses centrais do
sistema antes de sua implementação completa. Essa estratégia possibilita a identificação
precoce de falhas, melhorias de usabilidade e adequação às necessidades dos usuários.


---

### Página 5 de 14


2. DEFINIÇÃO DO MVP (Produto Mínimo Viável)

O MVP do SIMAD consiste em uma versão funcional do sistema que contempla as
funcionalidades essenciais para o registro e acompanhamento de ocorrências.

O objetivo do MVP é validar o fluxo operacional básico da gestão de eventos, incluindo:

   ●   registro de ocorrências;
   ●   consulta de dados;
   ●   atualização de status;
   ●   acompanhamento do histórico;
   ●   classificação de risco.
   ●   envio de alertas

O desenvolvimento do MVP será realizado utilizando a linguagem Python, com foco na
implementação da lógica de negócio e integração com banco de dados.




3. FUNCIONALIDADES ESSENCIAIS

As funcionalidades essenciais foram definidas com base no núcleo operacional do sistema,
sendo indispensáveis para validação do modelo proposto.

3.1 Funcionalidades incluídas

   ● Autenticação de usuários (login simplificado);
   ● Cadastro de ocorrências com dados estruturados;
   ● Consulta de ocorrências registradas;
   ● Atualização de status das ocorrências;
   ● Registro do histórico de alterações;
   ● Classificação das ocorrências por nível de risco (R1, R2, R3 e R4);
   ● Aplicação de regras de negócio relacionadas ao fluxo de atendimento.


---

### Página 6 de 14


4. HIPÓTESE DE PESQUISA E OBJETIVOS DE VALIDAÇÃO

4.1 Hipótese principal

       A implementação de um sistema estruturado para registro e acompanhamento de
       ocorrências, com atualização de status e classificação de risco, contribui para a
       melhoria da organização, rastreabilidade e tomada de decisão no atendimento de
       eventos pela Defesa Civil.



4.2 Objetivos de validação

O protótipo será utilizado para validar:

   ●    a usabilidade do sistema;
   ●    a clareza das informações apresentadas;
   ●    a compreensão do fluxo de atendimento;
   ●    a eficiência na execução das tarefas;
   ●    a utilidade da classificação de risco para priorização das ocorrências.




5. DELIMITAÇÃO DO ESCOPO (Funcionalidades fora do MVP)

Para garantir foco no desenvolvimento do núcleo do sistema, foram excluídas do MVP as
seguintes funcionalidades:

   ●    sistema automatizado de notificações em tempo real;
   ●    integração com APIs externas (meteorológicas ou sensores);
   ●    desenvolvimento de aplicação mobile;
   ●    painel analítico avançado com visualizações gráficas;
   ●    controle avançado de permissões e perfis de acesso.

Essas funcionalidades poderão ser consideradas em versões futuras do sistema.




6. PLANEJAMENTO DOS CICLOS DE DESENVOLVIMENTO


---

### Página 7 de 14


O desenvolvimento do protótipo será estruturado em sprints quinzenais, conforme metodologia
ágil, permitindo evolução incremental do sistema.

Sprint 1 – Planejamento dos protótipos

   ● levantamento e validação de requisitos;

   ● definição do fluxo de ocorrências;

   ● elaboração dos protótipos de interface;

   ● modelagem inicial do banco de dados.

Sprint 2 – Implementação inicial

   ● definição da arquitetura do sistema;

   ● configuração do ambiente de desenvolvimento;

   ● implementação do login;

   ● desenvolvimento do cadastro e consulta de ocorrências.

Sprint 3 – Funcionalidades principais

   ● implementação da atualização de status;

   ● aplicação das regras de negócio;

   ● integração com mapa;

   ● testes funcionais iniciais.

Sprint 4 – Ajustes e documentação

   ● correção de erros;

   ● validação do sistema;

   ● elaboração do relatório técnico.


---

### Página 8 de 14


Sprint 5 – Finalização

   ● revisão geral do sistema;

   ● preparação e realização da apresentação final.


7. DISTRIBUIÇÃO DAS RESPONSABILIDADES

A equipe foi organizada de forma funcional e progressiva, considerando as demandas de cada
sprint e promovendo a especialização dos integrantes, sem comprometer a colaboração entre
as diferentes etapas do projeto.

SPRINTS E RESPONSÁVEIS


 Integrante                                   Responsabilidade

 Taissa                                       Levantamento e validação de requisitos;
                                              definição e revisão das regras de negócio;
                                              modelagem inicial de dados; integração do
                                              sistema; simulação de uso com cenários
                                              reais.

 Maria                                        Configuração do ambiente do projeto;
                                              desenvolvimento do módulo de
                                              autenticação; implementação do mapa
                                              interativo; apoio à documentação técnica.

 Hyandra                                      Apoio à configuração inicial do sistema;
                                              classificação de risco das ocorrências (R1 a
                                              R4); elaboração do relatório técnico em
                                              conjunto com a equipe.

 Leticia                                      Criação dos protótipos das telas principais;
                                              integração entre front-end, back-end e banco
                                              de dados; implementação da atualização de
                                              status; ajustes e correções do sistema.

 Jeyson                                       Desenvolvimento das funcionalidades
                                              centrais do back-end em Python; cadastro e
                                              consulta de ocorrências; implementação do
                                              sistema de notificações; elaboração do plano
                                              de validação.

 Equipe (todos)                               Revisão das sprints; testes funcionais;
                                              validação do sistema; revisão da
                                              documentação; treinamento e apresentação
                                              final.


---

### Página 9 de 14


8. FERRAMENTAS E TECNOLOGIAS


As ferramentas e tecnologias selecionadas visam apoiar, de forma integrada, todas as etapas do
desenvolvimento do projeto, abrangendo planejamento, prototipação, implementação,
documentação, comunicação, armazenamento e apresentação dos resultados.

   ● Python: utilizado para a implementação da lógica do sistema e desenvolvimento das
     funcionalidades centrais do protótipo.
   ● Visual Studio Code: empregado como ambiente de desenvolvimento, permitindo a
     escrita, organização e manutenção do código-fonte.
   ● GitHub: utilizado para controle de versão, armazenamento do código e apoio à
     colaboração entre os integrantes da equipe.
   ● Microsoft Azure: utilizado como plataforma de apoio ao desenvolvimento e à
     organização da infraestrutura tecnológica do projeto, especialmente em atividades
     relacionadas a banco de dados, integração e testes.
   ● DBeaver: empregado na modelagem, visualização e gerenciamento do banco de dados,
     facilitando a criação de estruturas, consultas e validações.
   ● Figma: utilizado na prototipação das interfaces e no planejamento da experiência do
     usuário, permitindo a construção prévia das telas do sistema.
   ● Lovable: utilizado como ferramenta de apoio à prototipação e à construção inicial de
     interfaces, favorecendo a experimentação rápida de soluções visuais.
   ● Canva: utilizado na produção de materiais visuais, organização da identidade visual do
     projeto e elaboração de apresentações.
   ● Adobe: utilizado como suporte à edição e ao refinamento de elementos gráficos e
     visuais, contribuindo para a qualidade estética dos materiais produzidos.
   ● Google Sheets: utilizado para o gerenciamento do backlog, planejamento das sprints,
     distribuição de tarefas e acompanhamento das atividades do projeto.
   ● Google Docs: utilizado para a escrita colaborativa, revisão e organização de
     documentos acadêmicos e técnicos do projeto.
   ● SharePoint: utilizado para armazenamento, compartilhamento e organização de
     arquivos, permitindo maior controle e centralização dos documentos da equipe.
   ● Draw.io: utilizado para a elaboração de diagramas, fluxos, modelagens conceituais e
     representações visuais da arquitetura do sistema.
   ● ChatGPT e outras ferramentas de inteligência artificial: utilizadas como apoio ao
     desenvolvimento, contribuindo para organização de ideias, revisão textual, estruturação
     de documentos, apoio à programação e esclarecimento de dúvidas técnicas.


---

### Página 10 de 14


9. ESTRATÉGIA DE AVALIAÇÃO DO PROTÓTIPO

A avaliação do protótipo tem como finalidade verificar se o sistema proposto atende, de forma
satisfatória, às necessidades previstas para o MVP, especialmente quanto à usabilidade, clareza
do fluxo operacional, compreensão das informações exibidas e apoio à execução das tarefas
relacionadas ao registro e acompanhamento de ocorrências.

Nesse contexto, a estratégia de avaliação foi planejada para observar não apenas se o usuário
consegue utilizar o sistema, mas também como ele interage com o protótipo, quais dificuldades
encontra, quais funcionalidades compreende com maior facilidade e em que medida o sistema
contribui para a organização do atendimento das ocorrências.



9.1 Procedimento de teste

O protótipo será submetido a testes baseados em cenários simulados de uso, elaborados a
partir de situações compatíveis com o contexto operacional da Defesa Civil. Cada participante
será convidado a interagir com o sistema a partir de um roteiro de tarefas previamente definido,
de modo a reproduzir o uso esperado da solução.

Durante a avaliação, os participantes deverão executar, no mínimo, as seguintes ações:

   ● realizar o registro de uma nova ocorrência, preenchendo as informações essenciais
     solicitadas pelo sistema;
   ● consultar ocorrências previamente cadastradas;
   ● atualizar o status de uma ocorrência, simulando sua evolução ao longo do atendimento;
   ● interpretar a classificação de risco atribuída à ocorrência, compreendendo sua função
     no processo de priorização;
   ● relatar sua percepção sobre clareza, facilidade de uso e utilidade das funcionalidades
     apresentadas.

A aplicação dos testes ocorrerá de forma guiada, com acompanhamento da equipe, de modo a
possibilitar a observação do comportamento dos participantes e o registro das principais
dificuldades encontradas durante a interação com o protótipo.

Além disso, serão utilizados cenários de teste que permitam avaliar a coerência do fluxo do
sistema, tais como:

   ●   registro de ocorrência de risco baixo;
   ●   atualização de ocorrência em atendimento;
   ●   classificação de ocorrência prioritária;
   ●   consulta de histórico de uma ocorrência já cadastrada.

Essa abordagem permitirá verificar não apenas a execução técnica das tarefas, mas também a
capacidade do protótipo de representar um fluxo de uso coerente, compreensível e aderente ao
contexto para o qual foi concebido.


---

### Página 11 de 14


9.2 Perfil dos usuários

A avaliação será conduzida com participantes que apresentem potencial de contribuição para a
análise funcional e operacional do sistema. Para isso, serão considerados os seguintes perfis:

   ● integrantes do grupo, que atuarão na validação interna do protótipo, com foco na
     identificação de inconsistências técnicas, falhas operacionais e oportunidades de
     melhoria;
   ● agentes da Defesa Civil, ou usuários com perfil compatível, que poderão avaliar a
     aderência do sistema ao contexto prático de uso, especialmente quanto ao fluxo de
     atendimento, utilidade das informações e aplicabilidade das funcionalidades
     propostas.

A escolha desses perfis se justifica pela necessidade de combinar duas perspectivas
complementares: a perspectiva técnica, vinculada ao desenvolvimento e à validação estrutural
do sistema, e a perspectiva de uso, relacionada à aderência do protótipo às demandas
operacionais do ambiente em que a solução poderá ser aplicada.

Sempre que possível, será buscada a participação de usuários que possuam familiaridade com
atividades de registro, acompanhamento ou priorização de ocorrências, de modo a tornar a
avaliação mais representativa e consistente.



9.3 Métodos de avaliação

A estratégia de avaliação adotará uma abordagem combinada, reunindo diferentes métodos de
coleta de dados, com o objetivo de ampliar a confiabilidade da análise e permitir uma
compreensão mais completa do desempenho do protótipo.

a) Teste de usabilidade

O teste de usabilidade será aplicado com o objetivo de verificar se os participantes conseguem
utilizar o sistema de forma eficiente, compreensível e satisfatória. Nesse procedimento, cada
usuário deverá executar tarefas específicas no protótipo, enquanto a equipe observará o grau
de facilidade ou dificuldade encontrado durante a navegação.

Esse método permitirá identificar aspectos como:

   ●   clareza das telas e comandos;
   ●   facilidade de aprendizado do sistema;
   ●   coerência do fluxo de interação;
   ●   compreensão das funcionalidades;
   ●   capacidade do usuário de concluir as tarefas propostas sem auxílio excessivo.

A aplicação do teste de usabilidade é especialmente relevante porque o sistema pretende apoiar
processos operacionais, exigindo que o usuário consiga interagir com rapidez, segurança e
entendimento adequado das informações apresentadas.


---

### Página 12 de 14


b) Questionário estruturado

Após a realização das tarefas no protótipo, será aplicado um questionário estruturado com o
objetivo de coletar a percepção dos participantes sobre a experiência de uso. O instrumento
buscará reunir informações sobre:

   ●   facilidade de utilização;
   ●   clareza das informações exibidas;
   ●   compreensão do fluxo de status;
   ●   utilidade da classificação de risco;
   ●   percepção geral de organização e aplicabilidade do sistema.

O questionário permitirá transformar a percepção dos usuários em dados comparáveis,
favorecendo a análise sistemática dos resultados. Para isso, poderão ser utilizadas perguntas
fechadas em escala de concordância ou satisfação, complementadas por espaço para
observações qualitativas.



c) Observação direta

A observação direta será utilizada durante a execução dos testes para registrar comportamentos,
dúvidas, hesitações, erros recorrentes e dificuldades de navegação. Trata-se de um método
importante porque permite identificar problemas que nem sempre são verbalizados pelo
participante ou captados integralmente por questionários.

Durante a observação, serão registrados aspectos como:

   ●   tempo necessário para iniciar e concluir cada tarefa;
   ●   necessidade de ajuda externa;
   ●   pontos de confusão na interface;
   ●   erros de preenchimento ou interpretação;
   ●   reações diante da lógica de funcionamento do sistema



10. MÉTRICA DE SUCESSO
As seguintes métricas serão utilizadas para avaliar o desempenho do protótipo:

10.1 Eficiência operacional

   ● Tempo máximo de 2 minutos para registro de ocorrência.

10.2 Taxa de sucesso

   ● Pelo menos 80% dos usuários devem completar as tarefas sem auxílio.


---

### Página 13 de 14


10.3 Satisfação do usuário

   ● Média mínima de 8/10 no questionário.

10.4 Compreensão do sistema

   ● Pelo menos 80% dos usuários devem compreender corretamente o fluxo de status.



11. CONSIDERAÇÕES FINAIS
O plano de prototipação do SIMAD foi estruturado com base em princípios de
desenvolvimento incremental e validação empírica, buscando assegurar que o sistema atenda
às necessidades dos usuários e apresente viabilidade técnica e operacional.

A adoção de um MVP permite reduzir riscos, melhorar a qualidade do sistema e orientar futuras
evoluções com base em evidências coletadas durante os testes.




12. REFERÊNCIAS
ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 6023: Informação e
documentação – Referências – Elaboração. Rio de Janeiro: ABNT, 2018. Disponível em:
https://www.abntcatalogo.com.br/norma.aspx?ID=36818. Acesso em: 14 nov. 2025.

BRASIL. Organização das Nações Unidas no Brasil. Objetivos de Desenvolvimento
Sustentável (ODS). Brasília, 2022. Disponível em: https://brasil.un.org/pt-br/sdgs. Acesso

PRESSMAN, Roger S.; MAXIM, Bruce R. Engenharia de software: uma abordagem
profissional. 8. ed. Porto Alegre: AMGH, 2016.


---

### Página 14 de 14


KRUG, Steve. Não me faça pensar: uma abordagem de bom senso à usabilidade na web.
Rio de Janeiro: Alta Books, 2014.

NIELSEN, Jakob. Usability Engineering. San Francisco: Morgan Kaufmann, 1993.

PREECE, Jennifer; ROGERS, Yvonne; SHARP, Helen. Design de interação: além da
interação humano-computador. Porto Alegre: Bookman, 2005.

ROGERS, Yvonne; SHARP, Helen; PREECE, Jennifer. Design de interação: além da
interação humano-computador. 3. ed. Porto Alegre: Bookman, 2013.

SOMMERVILLE, Ian. Engenharia de software. 10. ed. São Paulo: Pearson, 2019.