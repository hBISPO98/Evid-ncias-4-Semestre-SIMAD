# Relatorio-Final_PEX3

> Reprodução pública de todo o texto extraído do documento acadêmico, em sequência de páginas. Matrículas e dados de contato foram ocultados. Elementos gráficos complexos e diagramação original podem diferir do PDF. O PDF original permanece sob guarda acadêmica.



---

### Página 1 de 45


INSTITUTO FEDERAL DE EDUCAÇÃO, CIÊNCIA E TECNOLOGIA DE SÃO PAULO
                     CAMPUS SÃO PAULO PIRITUBA
     CURSO TECNOLOGIA EM ANÁLISE E DESENVOLVIMENTO DE SISTEMAS




                        Hiandra Evellyn Ferreira Bispo
                            Jeyson Cândido Alves
                          Letícia Brondi Carvalheiro
                          Maria Clara Ferreira Lima
                       Taíssa De Pieri Ribeiro De Souza




     SIMAD – Sistema Integrado de Monitoramento e Alerta de Desastres
Aplicação desenvolvida para apoio às atividades da Defesa Civil de Campo Limpo
                                   Paulista




                                  São Paulo
                                    2026


---

### Página 2 de 45


                        Hiandra Evellyn Ferreira Bispo
                            Jeyson Cândido Alves
                          Letícia Brondi Carvalheiro
                          Maria Clara Ferreira Lima
                       Taíssa De Pieri Ribeiro De Souza




     SIMAD – Sistema Integrado de Monitoramento e Alerta de Desastres
Aplicação desenvolvida para apoio às atividades da Defesa Civil de Campo Limpo
                                   Paulista




                                    Relatório técnico apresentado à disciplina
                                    Projeto de Extensão III como requisito
                                    parcial para avaliação do semestre.




                                  São Paulo
                                    2026


---

### Página 3 de 45


                                   RESUMO
Este relatório apresenta as atividades desenvolvidas no projeto de extensão
SIMAD — Sistema Integrado de Monitoramento e Alerta de Desastres, realizado
no âmbito da disciplina Projeto de Extensão III, do curso de Tecnologia em
Análise e Desenvolvimento de Sistemas do Instituto Federal de Educação,
Ciência e Tecnologia de São Paulo — Câmpus São Paulo Pirituba.

O projeto foi desenvolvido com foco no apoio às atividades da Defesa Civil de
Campo Limpo Paulista/SP, buscando contribuir para a modernização dos
processos de registro de ocorrências, acompanhamento de atendimentos,
emissão de alertas, visualização de informações operacionais e organização de
dados relacionados ao monitoramento de situações de risco.

Durante o desenvolvimento do projeto foram realizadas atividades de
levantamento de requisitos, análise do problema, prototipação, modelagem do
sistema, definição de regras de negócio, organização do backlog, planejamento
de sprints, desenvolvimento do Produto Mínimo Viável — MVP — e validação
inicial das principais funcionalidades previstas para a plataforma.

Para a concepção do MVP, o sistema foi estruturado inicialmente com tecnologias
de baixo custo e rápida implantação, como HTML5, CSS3, JavaScript Vanilla,
PHP e banco de dados relacional em ambiente de hospedagem compartilhada.
Essa escolha permitiu validar a proposta de forma objetiva, considerando as
limitações de prazo, orçamento e disponibilidade da equipe. Ao mesmo tempo, a
arquitetura do projeto foi pensada de forma evolutiva, prevendo uma futura
migração para tecnologias mais robustas, como Python com FastAPI e banco de
dados em nuvem, caso a solução venha a ser ampliada para uso operacional
contínuo.

Como resultado, foi possível desenvolver um protótipo funcional do SIMAD,
contemplando os principais fluxos de registro de ocorrências, gestão de status,
visualização de painéis, organização de alertas e estruturação de dados para
apoio à tomada de decisão. O projeto demonstra a viabilidade técnica e social de
uma solução integrada para a Defesa Civil municipal, contribuindo para a
aplicação prática dos conhecimentos adquiridos no curso e para o fortalecimento
da gestão pública de riscos e desastres.



Palavras-chave: Projeto de Extensão. SIMAD. Defesa Civil. PHP. Monitoramento
de desastres. Desenvolvimento ágil.


---

### Página 4 de 45


                             SUMÁRIO
1. INTRODUÇÃO​                                 5
    1.1. Contextualização do Problema​         5
    1.2. Objetivo Geral​                       6
    1.3. Objetivos Específicos​                6
    1.4. Justificativa​                        6
2. DESCRIÇÃO DA SOLUÇÃO​                       8
    2.1. Visão Geral da Solução​               8
    2.2. Funcionalidades Principais​           8
    2.3. Diferenciais da Solução​              9
    2.4. Diagramas e Representações​           9
3. LEVANTAMENTO E DEFINIÇÃO DOS REQUISITOS​   21
    3.1. Requisitos Funcionais​               21
    3.2. Requisitos Não-Funcionais​           22
    3.3. Regras de Negócio​                   23
    3.4. Priorização dos Requisitos​          24
4. ANÁLISE ESTATÍSTICA E ESTUDO DOS DADOS​    26
    4.1. Fonte dos Dados​                     26
    4.2. Tratamento dos Dados​                26
    4.3. Análises Estatísticas​               26
    4.4. Resultados Esperados​                27
5. PROCESSO DE DESENVOLVIMENTO​               28
    5.1. Metodologia Utilizada​               28
    5.2. Planejamento das Atividades​         28
    5.3. Organização da Equipe​               30
    5.4. Ferramentas Utilizadas​              31
    6.1. Fluxos de Usuário​                   32
    6.2. Apresentação dos Protótipos​         33
    6.3. Decisões de Design​                  39
7. VALIDAÇÃO DOS PROTÓTIPOS​                  39
    7.2. Resultados Esperados​                40
    7.3. Melhorias Propostas​                 41
8. CONSIDERAÇÕES FINAIS​                      42
REFERÊNCIAS​                                  43
APÊNDICES E ANEXOS​                           45


---

### Página 5 de 45


1. ​   INTRODUÇÃO


1.1. ​ Contextualização do Problema

O município de Campo Limpo Paulista apresenta histórico de eventos adversos
associados à dinâmica climática, geotécnica e urbana, incluindo chuvas intensas,
alagamentos, enxurradas, escorregamentos de encostas, vendavais, quedas de
árvores, queimadas urbanas e incêndios em vegetação. Em períodos críticos,
especialmente durante a estação chuvosa, os volumes de precipitação podem se
concentrar em poucas horas, elevando rapidamente o risco de desastres e
exigindo respostas operacionais imediatas, coordenadas e baseadas em
informações confiáveis.

Apesar da relevância dessas demandas, a estrutura tecnológica disponível para
apoio à tomada de decisão ainda é fragmentada. Os agentes da Defesa Civil
dependem de múltiplas plataformas externas, como CEMADEN, INMET e
CPTEC, além de ferramentas internas não integradas, como planilhas, grupos de
mensagens, registros manuais e documentos avulsos. Essa dispersão dificulta a
análise situacional, compromete a rastreabilidade das ações, aumenta o risco de
perda de informações e limita a capacidade do órgão em emitir alertas
tempestivos com base em dados organizados.

Outro desafio importante está relacionado à ausência de um mecanismo único
para registrar ocorrências, acompanhar o ciclo de atendimento, visualizar áreas
vulneráveis, consultar indicadores meteorológicos e gerar relatórios gerenciais.
Em um contexto de gestão de riscos e desastres, a falta de integração entre
dados, pessoas e processos pode comprometer tanto a prevenção quanto a
resposta emergencial.

Diante desse cenário, o projeto SIMAD propõe uma plataforma integrada de apoio
à Defesa Civil Municipal, voltada à centralização de informações, padronização de
fluxos, registro de ocorrências, apoio à emissão de alertas e organização de
dados para subsidiar a tomada de decisão.


---

### Página 6 de 45


1.2. ​ Objetivo Geral

Desenvolver uma plataforma web integrada de apoio à Defesa Civil Municipal de
Campo Limpo Paulista, capaz de centralizar o registro de ocorrências, apoiar o
monitoramento de riscos, organizar alertas e fornecer informações operacionais
para auxiliar a tomada de decisão em situações de prevenção, preparação,
resposta e acompanhamento de eventos adversos.as.



1.3. ​ Objetivos Específicos

O SIMAD possui os seguintes objetivos específicos:

   ●​ Integrar, em uma interface única, dados provenientes de fontes
      meteorológicas e hidrológicas externas (CEMADEN, INMET, CPTEC).
   ●​ Padronizar o registro e acompanhamento do ciclo de vida das ocorrências
      pelos agentes da Defesa Civil.
   ●​ Disponibilizar mapas com camadas de áreas vulneráveis (R3/R4), pontos
      críticos e ocorrências ativas.
   ●​ Permitir que moradores recebam alertas georreferenciados e orientações
      de autoproteção.
   ●​ Gerar relatórios gerenciais que apoiem o planejamento e a prestação de
      contas da Defesa Civil.
   ●​ Garantir requisitos mínimos de segurança, desempenho, usabilidade e
      escalabilidade.


1.4. ​ Justificativa

O projeto SIMAD justifica-se por sua relevância social, operacional, tecnológica e
acadêmica.

Do ponto de vista social, o sistema busca contribuir para a proteção da
população, especialmente em áreas sujeitas a eventos adversos como
alagamentos, escorregamentos, quedas de árvores, vendavais e incêndios em
vegetação. Ao facilitar o registro de ocorrências e a comunicação de alertas, a
plataforma pode auxiliar na redução de danos humanos, materiais e ambientais.

Do ponto de vista operacional, a Defesa Civil Municipal necessita de ferramentas
que   permitam         maior   rastreabilidade,   padronização   e   organização   das
informações. A utilização de registros dispersos dificulta o acompanhamento das
ações e a produção de relatórios. O SIMAD propõe uma solução centralizadora,


---

### Página 7 de 45


permitindo melhor gestão dos chamados, dos status de atendimento, dos alertas
e dos dados históricos.

Do ponto de vista tecnológico, o projeto apresenta uma aplicação prática de
desenvolvimento de software voltada a um problema real da administração
pública. A solução contempla conceitos de front-end, back-end, banco de dados,
APIs, autenticação, dashboards, mapas interativos, prototipação e evolução
arquitetural.

Do ponto de vista acadêmico, o projeto proporciona aos estudantes a
oportunidade de aplicar conhecimentos adquiridos no curso de Análise e
Desenvolvimento de Sistemas em parceria com um órgão público municipal,
aproximando a formação técnica da realidade social e institucional.

Além disso, o SIMAD está alinhado aos Objetivos de Desenvolvimento
Sustentável, especialmente ao ODS 9 — Indústria, Inovação e Infraestrutura, ao
ODS 11 — Cidades e Comunidades Sustentáveis e ao ODS 13 — Ação Contra a
Mudança Global do Clima.


---

### Página 8 de 45


2. ​      DESCRIÇÃO DA SOLUÇÃO


2.1. ​ Visão Geral da Solução

O SIMAD é uma plataforma web destinada ao apoio das atividades da Defesa
Civil de Campo Limpo Paulista. A solução permite que moradores registrem
ocorrências, agentes acompanhem os atendimentos e administradores gerenciem
dados, usuários e parâmetros do sistema.

A versão inicial foi desenvolvida como Produto Mínimo Viável, priorizando
funcionalidades essenciais para demonstrar o fluxo principal do sistema. Foram
utilizadas tecnologias simples e acessíveis, como HTML5, CSS3, JavaScript
Vanilla, PHP e banco de dados relacional.

O sistema foi estruturado em três perfis principais:

       ●​ Morador : Registra ocorrências, acompanha protocolos e recebe alertas.
       ●​ Agente : Analisa ocorrências, atualiza status e emite alertas.
       ●​ Administrador : Gerencia usuários, permissões, parâmetros e informações
          do sistema.

2.2. ​ Funcionalidades Principais

As funcionalidades centrais do SIMAD são::

       ●​ Cadastro e autenticação de usuários.
       ●​ Controle de acesso por perfil.
       ●​ Registro de ocorrências.
       ●​ Consulta e filtragem de ocorrências.
       ●​ Atualização de status.
       ●​ Geração de protocolo.
       ●​ Emissão manual de alertas.
       ●​ Painel com indicadores operacionais.
       ●​ Mapa com ocorrências e pontos críticos.
       ●​ Relatórios gerenciais.
       ●​ Estrutura para integração futura com dados meteorológicos.


---

### Página 9 de 45


2.3. ​ Diferenciais da Solução

No estágio atual do projeto, o SIMAD possui funcionalidades essenciais já
implementadas no MVP, como cadastro de usuários, login, definição de perfis de
acesso, registro de ocorrências, consulta de chamados, atualização de status e
painel operacional inicial.

Algumas funcionalidades encontram-se parcialmente implementadas, pois ainda
dependem de ajustes técnicos, testes ou ampliação de recursos. É o caso dos
mapas, dos alertas, dos relatórios e dos filtros gerenciais, que já foram previstos
na estrutura do sistema, mas ainda precisam ser aperfeiçoados para uso
completo.

Para versões futuras, estão previstas integrações com fontes externas de dados,
como CEMADEN, INMET e CPTEC, além da emissão automática de alertas,
envio de notificações por SMS, e-mail ou push, migração para FastAPI e
utilização de banco de dados em nuvem.

Essa distinção permite apresentar o projeto de forma mais realista, deixando claro
o que já foi desenvolvido, o que está em aperfeiçoamento e o que faz parte da
evolução planejada do sistema.



2.4. ​ Diagramas e Representações

O sistema foi modelado com base nos perfis de Morador, Agente da Defesa Civil
e Administrador. Foram elaborados diagramas para representar jornadas, casos
de uso e atividades.

Jornada do Usuário

A jornada do usuário apresenta as principais ações de cada perfil. O Morador
acessa o sistema, registra ocorrências e acompanha protocolos. O Agente
consulta os chamados, atualiza os status e emite alertas. O Administrador
gerencia usuários, parâmetros e indicadores.


---

### Página 10 de 45


            Jornada do Usuário (Morador/Agente/Administrador)

                     Figura 1 — Jornada do Usuário - SIMAD MVP




                          Fonte: elaborado pelo grupo, 2026.




A Figura 1 apresenta a jornada dos três perfis de usuário do MVP. O Morador
registra ocorrências, acompanha protocolos e recebe alertas. O Agente da Defesa
Civil analisa os chamados, atualiza os status e emite alertas. O Administrador
gerencia usuários, parâmetros e indicadores.

As setas tracejadas indicam a integração entre os perfis: a ocorrência registrada
pelo morador é encaminhada para análise do agente, enquanto os alertas
emitidos pela Defesa Civil retornam ao morador como notificações.


---

### Página 11 de 45


                                   Casos de Uso

                          Figura 2 — Diagrama de Casos de Uso




                           Fonte: elaborado pelo grupo, 2026.



O Diagrama de Casos de Uso, apresentado na Figura 2, representa a relação
entre os atores do sistema e as funcionalidades previstas para o SIMAD. Nele, é
possível observar a atuação do Morador, do Agente da Defesa Civil, do
Administrador e do Sistema Meteorológico, bem como os módulos associados à
gestão de usuários, registro e acompanhamento de ocorrências, emissão de
alertas, notificações, vistorias e painel meteorológico.


---

### Página 12 de 45


A figura evidencia que cada perfil possui responsabilidades específicas dentro da
plataforma. O Morador interage principalmente com o registro de ocorrências e o
recebimento de alertas; o Agente da Defesa Civil atua na análise dos chamados,
atualização de status e emissão de alertas; o Administrador gerencia usuários,
parâmetros e configurações; e o Sistema Meteorológico fornece dados para apoio
ao monitoramento.

A partir desse diagrama, foram selecionados os principais casos de uso do MVP:
registrar ocorrência, emitir alerta manual e estruturar a emissão automática de
alertas. Esses casos foram priorizados por representarem o fluxo central do
sistema, desde a entrada da informação pelo cidadão até sua análise operacional
pela Defesa Civil.




Quadro 01 — CDU Registrar Ocorrência

 Ator Principal      Agente de Defesa Civil / Morador
 Resumo Geral        Permite o registro manual de incidentes e eventos adversos pela
                     população ou por agentes de campo no município de Campo
                     Limpo Paulista, visando dar início ao fluxo de triagem e resposta
                     operacional.
 Pré-condição        Usuário autenticado com perfil de Agente ou Morador.
 Fluxo Principal     1. Usuário acessa o módulo de ocorrências e seleciona "Nova
                     Ocorrência".
                     2. Sistema exibe formulário com campos obrigatórios e
                     opcionais.
                     3. Usuário preenche tipo, localização, descrição, nível de
                     urgência, fotos e classificação de risco.
                     4. Sistema valida os dados e gera um protocolo (ID) único.
                     5. Ocorrência é salva com status "Aberta" e inserida na lista de
                     ocorrências ativas.
 Pós-condições       Ocorrência registrada no banco de dados com status "Aberta" e
                     identificador único gerado.
 Restrições                ●​ Bloquear registros sem os campos obrigatórios
                              mínimos preenchidos.

                           ●​ Proibir a inserção de anexos cujos formatos não sejam
                              de imagem/mídia mapeados (fotos/anexos).


---

### Página 13 de 45


                        ●​ Garantir unicidade matemática total do protocolo
                           gerado (CA02).
Fluxos            [FA01 - Cancelamento pelo usuário] Se o usuário decidir
Alternativos      desistir do envio a qualquer momento antes do passo 5, ele clica
                  em "Cancelar". O sistema descarta os dados preenchidos locais
                  e retorna à tela anterior sem registrar nada na base.

                  [FA02 - Falha de Geolocalização] Se o dispositivo não
                  conseguir capturar as coordenadas de GPS automáticas, o
                  sistema habilita obrigatoriamente um campo de busca textual de
                  endereço para preenchimento manual pelo usuário.
                           Elaborado pela equipe, 2026.




Quadro 02 — CDU Emissão Automática de Alerta

Ator Principal    Sistema (processo automatizado), Sistema Meteorológico (Ator
                  Secundário)
Resumo Geral      O sistema monitora de forma contínua e integrada os dados de
                  telemetria externa vindos de órgãos de meteorologia. Quando os
                  índices acumulados ultrapassam os parâmetros críticos definidos
                  pela gestão, o sistema dispara notificações de autoproteção
                  automaticamente sem intervenção humana.
Pré-condição      Gatilhos de alerta configurados por Administrador (RF008);
                  integração com fontes externas ativa.
Fluxo Principal   1. Sistema recebe dados meteorológicos das APIs externas
                  (CEMADEN/INMET/CPTEC).
                  2. Compara indicadores com os limiares configurados por região.
                  3. Ao identificar violação, cria registro de alerta com tipo,
                  severidade e área afetada.
                  4. Sistema identifica usuários cadastrados na área e envia
                  notificações.
                  5. Alerta fica disponível no painel para consulta pelos agentes.
Pós-condições     Alerta registrado no sistema; notificações enviadas aos usuários
                  afetados; alerta visível no painel.
Restrições           ●​ Atualização de indicadores meteorológicos deve ocorrer
                        em no máximo 60 segundos por ciclo de leitura
                        (RDES003).

                     ●​ Disparar o alerta somente se o índice consolidado romper
                        rigorosamente o teto numérico cadastrado na regra
                        regional.
Fluxos            [FA01 - Dados Incompletos da API] Se a API externa retornar
Alternativos      payload corrompido, vazio ou indisponibilidade técnica de rede, o


---

### Página 14 de 45


                  sistema registra um log interno de falha de integração de alta
                  prioridade no Grafana/Prometheus (RMO001) e mantém o último
                  estado meteorológico conhecido estável por segurança.

                  [FA02 - Usuário sem contatos cadastrados] Se o morador da
                  área não possuir push ou número válido preenchido, o sistema
                  registra o envio como "Não entregue" no histórico de mensagens
                  do usuário, mas mantém a entrega para os demais moradores de
                  forma independente.
                           Elaborado pela equipe, 2026.



Quadro 03 — CDU Emissão Manual de Alerta

Ator Principal    Agente de Defesa Civil / Administrador
Resumo Geral      Permite que operadores humanos autorizados realizem o envio
                  forçado de alertas emergenciais ou informativos direcionados à
                  população civil em virtude de análises visuais ou ordens
                  superiores, ignorando automações.
Pré-condição      Usuário autenticado com permissão de emissão de alertas
                  manuais.
Fluxo Principal   1. Usuário acessa o módulo de alertas e seleciona "Emitir Alerta
                  Manual".
                  2. Preenche tipo de alerta, nível de severidade, região afetada,
                  mensagem e validade.
                  3. Sistema valida as permissões do usuário.
                  4. O sistema executa, paralelamente, o registro do alerta manual
                  no banco de dados e o envio de notificações aos moradores da
                  área selecionada.
                  5. Alerta aparece no painel operacional.

Pós-condições     Alerta manual registrado e notificações enviadas aos moradores
                  da área selecionada.
Restrições           ●​ Todo alerta deve possuir obrigatoriamente um período
                        delimitado de início e fim de validade (RN21, CA05).

                     ●​ Validação rígida de privilégios antes da gravação do
                        registro; tentativas de invasão por perfis não
                        administrativos devem ser bloqueadas imediatamente.
Fluxos            [FA01 - Permissão Negada (Bloqueio)] Se o usuário tentar
Alternativos      forçar a rota de disparo de alertas através do sistema sem
                  possuir o perfil correto configurado, o sistema interrompe o
                  processo, não realiza o registro, exibe uma mensagem de erro na
                  tela e encerra a atividade imediatamente.
                           Elaborado pela equipe, 2026.


---

### Página 15 de 45


                                   Atividades

              Figura 3 — Diagrama de Atividades - Registrar Ocorrência




                         Fonte: elaborado pelo grupo, 2026.



A Figura 3 apresenta o Diagrama de Atividades do caso de uso “Registrar
Ocorrência”, demonstrando o fluxo entre o usuário e o Sistema SIMAD. O


---

### Página 16 de 45


processo inicia quando o Morador ou Agente seleciona a opção de nova
ocorrência, momento em que o sistema exibe o formulário de registro.

O diagrama mostra as principais etapas do processo: preenchimento dos dados,
validação das informações, verificação da localização e possibilidade de
cancelamento pelo usuário. Caso a geolocalização automática falhe, o sistema
permite a inserção manual do endereço. Após o envio, os dados são validados; se
houver inconsistências, o usuário é orientado a corrigir o formulário.

Quando as informações estão corretas, o SIMAD gera um identificador para a
ocorrência, registra os dados no banco com o status inicial “Recebida” e atualiza o
painel operacional. Dessa forma, o diagrama evidencia o caminho completo entre
o registro da ocorrência e sua entrada no fluxo de atendimento da Defesa Civil.


---

### Página 17 de 45


                Figura 4 — Diagrama de Atividades - Emitir Alerta Automático




                            Fonte: elaborado pelo grupo, 2026.



A Figura 4 apresenta o Diagrama de Atividades do caso de uso “Emitir Alerta
Automático”, demonstrando como o SIMAD poderá realizar a leitura de dados
meteorológicos externos e gerar alertas com base em parâmetros previamente
configurados.


---

### Página 18 de 45


O processo inicia de forma automática, com o sistema consultando
periodicamente as APIs externas. Quando os dados são recebidos corretamente,
o SIMAD verifica se algum indicador ultrapassou o limite definido para emissão de
alerta. Caso o limite seja atingido, o sistema registra o alerta, atualiza o painel
operacional e direciona a notificação aos moradores da área afetada.

O diagrama também contempla situações de falha, como indisponibilidade da API
ou retorno de dados incompletos. Nesses casos, o sistema registra a ocorrência
da falha e mantém a última informação válida disponível, evitando que dados
inconsistentes sejam utilizados na tomada de decisão.

Dessa forma, a figura evidencia a lógica prevista para automação dos alertas,
conectando dados meteorológicos, regras de negócio e comunicação com a
população.


---

### Página 19 de 45


Figura 5 — Diagrama de Atividades - Emitir Alerta Manual




           Fonte: elaborado pelo grupo, 2026.


---

### Página 20 de 45


A Figura 5 apresenta o Diagrama de Atividades do caso de uso “Emitir Alerta
Manual”, demonstrando o fluxo iniciado por um Agente da Defesa Civil ou
Administrador para criação e publicação de um alerta no sistema.

O processo começa com o preenchimento das informações do alerta, como tipo,
nível de severidade, região afetada, mensagem e período de validade. Em
seguida, o SIMAD verifica se o usuário possui permissão para realizar a ação.
Caso não tenha autorização, o sistema bloqueia o procedimento e exibe uma
mensagem de erro.

Quando a permissão é confirmada, o alerta é registrado no banco de dados,
exibido no painel operacional e direcionado aos moradores da área selecionada.
Dessa forma, o diagrama evidencia o controle de segurança e o fluxo necessário
para que alertas manuais sejam emitidos de forma organizada e rastreável.

Os diagramas apresentados nesta seção servem como base de modelagem do
SIMAD no escopo do MVP, documentando os principais fluxos do sistema e
apoiando as próximas etapas de desenvolvimento.


---

### Página 21 de 45


3. ​   LEVANTAMENTO E DEFINIÇÃO DOS REQUISITOS


3.1. ​ Requisitos Funcionais

Os requisitos funcionais foram levantados por meio de entrevistas com agentes
da Defesa Civil, análise de sistemas existentes (INMET, CEMADEN, CPTEC) e
discussões técnicas internas. O Quadro 05 apresenta os requisitos identificados.



Quadro 05 — Requisitos Funcionais do SIMAD

 Código        Nome                   Descrição
 RF001         Cadastro de Usuários   Permitir cadastro de usuários com perfis de
                                      Morador, Agente e Administrador, armazenando
                                      dados básicos e vinculando ao perfil de acesso
                                      correspondente.
 RF002         Autenticação e         Autenticar usuários via e-mail/senha e aplicar
               Controle de Acesso     controle de acesso por perfil.
 RF003         Recuperação de         Disponibilizar recuperação de senha via e-mail
               Senha                  ou SMS.
 RF004         Registro de            Permitir registro de ocorrências com tipo,
               Ocorrências            descrição, localização, urgência, risco, fotos e
                                      ação adotada.
 RF005         Atualização e          Gerenciar ciclo de vida das ocorrências:
               Encerramento de        Recebida → Em análise → Em atendimento →
               Ocorrências            Encaminhada → Aguardando retorno →
                                      Concluída / Cancelada.
 RF006         Consulta e Filtro de   Permitir consulta por data, tipo, status,
               Ocorrências            localização e agente responsável.
 RF007         Monitoramento          Exibir dados de CEMADEN, INMET e CPTEC:
               Meteorológico          precipitação, AWI, vento, radar e avisos.
               Integrado
 RF008         Configuração de        Permitir que administradores configurem limiares
               Gatilhos de Alerta     de alerta por área ou região.
 RF009         Emissão Automática     Gerar alerta automático quando indicador
               de Alertas             monitorado atingir limiar configurado.
 RF010         Emissão Manual de      Permitir que agentes autorizados emitam alertas
               Alertas                manuais independentemente de gatilhos.
 RF011         Notificações aos       Enviar notificações (push, SMS ou e-mail) com
               Moradores              informações sobre alerta e orientações.


---

### Página 22 de 45


 RF012        Módulo de Mapas           Oferecer módulo com camadas de setores de
                                        risco (R3/R4), ocorrências ativas e pontos
                                        críticos.
 RF013        Checklists e              Disponibilizar checklists padronizados para
              Formulários de Vistoria   preenchimento em campo.
 RF014        Dashboards                Apresentar painel com ocorrências ativas,
              Operacionais              alertas recentes e KPIs operacionais.
 RF015        Relatórios Gerenciais     Gerar relatórios consolidados por período, tipo,
                                        área e volume de alertas.
                          Fonte: elaborado pelo grupo, 2026.




3.2. ​ Requisitos Não-Funcionais

Os requisitos não funcionais estabelecem restrições de qualidade, segurança,
desempenho e conformidade. O Quadro 06 apresenta os principais.



Quadro 06 — Requisitos Não-Funcionais do SIMAD

 Código       Descrição                                        Categoria
 RP001        Sistema operacional antes de 1º de outubro       Projeto / Prazo
              (início do período chuvoso).
 RP003        Utilizar apenas tecnologias gratuitas ou de      Projeto / Orçamento
              baixo custo, sem licenças comerciais.
 RIG001       Interface legível em campo: contraste,           Interface
              simplicidade e cores de alerta
              (amarelo/laranja/vermelho).
 RIG003       Componentes responsivos adaptáveis a             Interface
              telas de 360px (mobile), 768px (tablet) e
              1280px+ (desktop).
 RA001        Acesso via navegadores modernos em               Acessibilidade
              computadores, tablets e celulares.
 RA002        Contraste adequado, textos ampliáveis e          Acessibilidade
              compatibilidade com leitores de tela
              (WCAG 2.1 nível AA).
 RD001        Páginas críticas carregam em até 5               Desempenho
              segundos em condições normais de rede.
 RD002        Suporte a ao menos 50 usuários                   Desempenho
              simultâneos sem degradação significativa.
 RD003        Atualização de indicadores meteorológicos        Desempenho
              em no máximo 60 segundos.


---

### Página 23 de 45


 RS001        Todas as comunicações protegidas por                Segurança
              HTTPS/TLS.
 RS002        Senhas armazenadas com hashing forte                Segurança
              (bcrypt ou argon2).
 RSP003       Conformidade com a LGPD: minimização                Segurança / Privacidade
              de dados, consentimento e controle de
              retenção.
 RSD005       Backups incrementais diários e completos            Segurança / Disponibilidade
              semanais; RTO < 6h e RPO < 24h.
 RM001        Métricas e logs centralizados via                   Manutenibilidade
              Prometheus, Grafana ou equivalentes.
 RM003        Testes unitários e de integração nos                Manutenibilidade
              componentes críticos, com cobertura
              mínima de 70%.
                             Fonte: elaborado pelo grupo, 2026.




3.3. ​ Regras de Negócio

As regras de negócio definem o comportamento esperado do sistema alinhado às
necessidades operacionais da Defesa Civil. O Quadro 07 apresenta as principais
regras.



Quadro 07 — Regras de Negócio do SIMAD

 Código       Nome                         Descrição
 RN01         Finalidade do sistema        O SIMAD permite o registro, acompanhamento e
                                           gestão de ocorrências, emissão de alertas e
                                           apoio à tomada de decisão da Defesa Civil.
 RN02         Perfis de acesso             O sistema possui três perfis: Morador, Agente e
                                           Administrador, cada um com permissões
                                           específicas.
 RN05         E-mail único                 Não é permitido o cadastro de dois usuários com
                                           o mesmo e-mail.
 RN10         Protocolo único              Toda ocorrência deve gerar um identificador
                                           único (ex.: SIMAD-2026-0001) para
                                           acompanhamento.
 RN11         Status inicial               Toda ocorrência deve ser registrada com status
                                           'Recebida'.
 RN13         Alteração de status          Somente agentes e administradores podem
                                           alterar o status das ocorrências.


---

### Página 24 de 45


 RN14          Exclusão lógica            Ocorrências não devem ser removidas
                                          fisicamente, preservando o histórico.
 RN19          Emissão de alertas         Agentes e administradores podem emitir alertas
                                          com nível de severidade: Informativo, Atenção,
                                          Alerta ou Emergência.
 RN21          Validade dos alertas       Todo alerta deve possuir período de início e fim
                                          de validade. Alertas vencidos não são exibidos
                                          como ativos.
 RN22          Alertas por região         Alertas podem ser associados a bairros ou
                                          setores específicos.
 RN24          Proteção de dados          Dados pessoais de moradores não devem ser
                                          exibidos publicamente no mapa.
 RN26          Avaliação do               Após resolução, o morador pode avaliar o
               atendimento                atendimento recebido. Cada ocorrência recebe
                                          no máximo uma avaliação.
                            Fonte: elaborado pelo grupo, 2026.




3.4. ​ Priorização dos Requisitos

A priorização foi definida com base no impacto operacional direto para a Defesa
Civil, considerando a restrição de entrega antes do período chuvoso (RP001) e o
escopo do MVP. O Quadro 08 apresenta a matriz de priorização MoSCoW.



Quadro 08 — Priorização MoSCoW dos Requisitos Funcionais

 Prioridade         Código            Funcionalidade             Justificativa
 Must Have          RF004             Registro de                Função central do sistema.
                                      Ocorrências                Sem ela, nenhum fluxo
                                                                 operacional pode ser
                                                                 suportado.
 Must Have          RF002             Autenticação e             Pré-condição técnica e de
                                      Controle de Acesso         segurança para todo o
                                                                 sistema.
 Must Have          RF005             Atualização de             O ciclo de vida das
                                      Ocorrências                ocorrências é o processo
                                                                 central da Defesa Civil.
 Must Have          RF009             Emissão Automática         Diferencial de valor e
                                      de Alertas                 requisito estratégico do
                                                                 sistema.


---

### Página 25 de 45


Must Have     RF007           Monitoramento                Fonte de dados para os
                              Meteorológico                gatilhos de alerta; sem ela,
                                                           RF009 não funciona.
Should Have   RF012           Módulo de Mapas              Amplamente demandado
                                                           pelos agentes em campo
                                                           para decisões rápidas.
Should Have   RF014           Dashboards                   Fundamental para
                              Operacionais                 coordenação em
                                                           emergências e tomada de
                                                           decisão.
Should Have   RF011           Notificações aos             Comunicação com a
                              Moradores                    população é objetivo
                                                           explícito do SIMAD.
Could Have    RF013           Checklists de Vistoria       Melhora a padronização,
                                                           mas pode ser suprida por
                                                           formulários físicos na 1ª
                                                           versão.
Could Have    RF015           Relatórios Gerenciais        Valor estratégico, mas não
                                                           impacta operações de
                                                           emergência imediatas.
Won’t Have    RF016           Rotas de fuga                Funcionalidade complexa
                              baseadas em grafos           que exige algoritmos de
                                                           otimização de rotas;
                                                           prevista para versões
                                                           futuras.
Won’t Have    RF017           Integração com               Fora do escopo do MVP;
                              drones/sensores IoT          requer infraestrutura física
                                                           não disponível no projeto.
                      Fonte: elaborado pelo grupo, 2026.


---

### Página 26 de 45


4. ANÁLISE ESTATÍSTICA E ESTUDO DOS DADOS


4.1. Fonte dos Dados

O SIMAD foi projetado para gerar dados a partir do uso da própria plataforma e,
em versões futuras, de integrações com fontes externas. Como o projeto ainda
está em fase de desenvolvimento e validação do MVP, os dados reais de
produção ainda não foram coletados. Assim, esta seção apresenta o plano de
coleta e as análises previstas para a implantação do sistema.

As principais fontes de dados previstas são os registros de ocorrências, o
histórico de alteração de status, os alertas emitidos, os dados de usuários, as
avaliações de atendimento e os relatórios gerenciais. Também está prevista, em
etapa futura, a integração com fontes meteorológicas externas, como CEMADEN
e INMET, para obtenção de informações sobre precipitação, vento e outros
indicadores relevantes.


4.2. Tratamento dos Dados

Os dados coletados pelo sistema deverão passar por tratamento antes de serem
utilizados em análises e relatórios. Esse processo inclui a remoção de registros
duplicados, a validação dos campos obrigatórios, a padronização de bairros, tipos
de ocorrência e status, além da organização das informações por período,
localidade, nível de urgência e responsável pelo atendimento.

Também está previsto o cálculo automático de indicadores operacionais, como
tempo de resposta e tempo de resolução das ocorrências. Esses dados deverão
ser armazenados de forma estruturada, respeitando critérios de segurança,
rastreabilidade e proteção de dados pessoais.


4.3. Análises Estatísticas

As análises estatísticas previstas têm como objetivo apoiar a avaliação do uso do
sistema e a tomada de decisão pela Defesa Civil. Entre os principais indicadores,
destacam-se a quantidade de ocorrências por período, a distribuição por bairro,


---

### Página 27 de 45


os tipos de eventos mais frequentes, o tempo médio de resposta, o tempo médio
de resolução e o percentual de ocorrências concluídas.

Também poderão ser analisados padrões sazonais, especialmente no período de
chuvas, além da recorrência de eventos em determinadas áreas do município.
Com o acúmulo de dados, o sistema poderá contribuir para identificar regiões
críticas, avaliar o desempenho dos atendimentos e orientar ações preventivas.


4.4. Resultados Esperados

Com a implantação do SIMAD, espera-se melhorar a organização dos registros,
reduzir a perda de informações e facilitar o acompanhamento das ocorrências. Os
dados coletados deverão apoiar a elaboração de relatórios, a visualização de
áreas com maior concentração de eventos e o planejamento das ações da Defesa
Civil.

Entre os resultados esperados, destacam-se a identificação de bairros críticos, a
análise da evolução das ocorrências ao longo do tempo, o acompanhamento dos
prazos de atendimento e a geração de informações úteis para decisões
operacionais e preventivas.

As análises serão apresentadas por meio de dashboards e relatórios exportáveis,
permitindo que os dados registrados no sistema sejam transformados em
informações gerenciais para apoio à atuação da Defesa Civil Municipal.


---

### Página 28 de 45


5. ​    PROCESSO DE DESENVOLVIMENTO


5.1. ​ Metodologia Utilizada

O desenvolvimento do SIMAD adota uma metodologia ágil incremental, com
ciclos organizados em sprints quinzenais. Essa abordagem permite que módulos
essenciais — como alertas, registros de ocorrência e painel meteorológico —
sejam validados progressivamente com os agentes da Defesa Civil, reduzindo o
risco de desalinhamento entre o sistema e a realidade operacional.

As atividades foram organizadas em um backlog gerenciado via planilha, com
tarefas distribuídas entre os integrantes a cada sprint. O acompanhamento do
progresso e a centralização dos documentos do projeto são realizados pelo
SharePoint, garantindo que toda a equipe tenha acesso às versões mais
atualizadas dos artefatos. As entregas ocorreram de forma incremental, com
revisões ao final de cada sprint envolvendo o grupo e, quando possível,
validações com os agentes da Defesa Civil.

A escolha pela metodologia incremental é justificada pelas restrições do projeto:
equipe reduzida (cinco integrantes), disponibilidade limitada dos especialistas da
Defesa Civil e prazo fixo de entrega antes do início do período chuvoso (1º de
outubro).

5.2. ​ Planejamento das Atividades

O ciclo de desenvolvimento do SIMAD utilizou metodologias ágeis, centralizando
o mapeamento de necessidades no Product Backlog. A listagem completa das
atividades e suas prioridades está apresentada a seguir.



Quadro 09 — Planejamento do Product Blacklog do SIMAD

 Código      Atividade                                     Categoria       Priorida
                                                                           de
 BK01        Apresentação do status atual do projeto e     Documentação    Alta
             alinhamento com stakeholders.
 BK02        Levantamento, análise e revisão detalhada     Análise         Alta
             dos requisitos funcionais e não funcionais.


---

### Página 29 de 45


 BK03        Definição e mapeamento do fluxo do ciclo           Análise           Alta
             de vida das ocorrências.
 BK04        Criação dos protótipos de interface de alta        Design            Média
             fidelidade das telas principais.
 BK05        Modelagem física e relacional do banco de          Desenvolvimento   Alta
             dados inicial (MySQL/HostGator).

 BK06        Planeamento arquitetural da solução futura         Arquitetura       Alta
             e desenho de rotas em Python (FastAPI).
 BK07        Configuração do ambiente do projeto,               Desenvolvimento   Média
             repositório e padrões de desenvolvimento.
 BK08        Desenvolvimento do módulo de                       Desenvolvimento   Média
             autenticação e controle de perfis de acesso.
 BK09        Desenvolvimento do formulário e lógica de          Desenvolvimento   Alta
             cadastro de ocorrências.
 BK10        Desenvolvimento da tela e filtros de consulta      Desenvolvimento   Alta
             de ocorrências registadas.
 BK11        Implementação da lógica de atualização de          Desenvolvimento   Alta
             status com registo de histórico.
 BK12        Aplicação das regras de negócio e triagem          Desenvolvimento   Alta
             por níveis de risco (R1 a R4).
 BK13        Integração do sistema com biblioteca de            Desenvolvimento   Média
             mapa interativo (visualização geográfica).
 BK14        Implementação do sistema de notificações           Desenvolvimento   Baixa
             de alterações de status para o cidadão.
 BK15        Execução de testes funcionais do sistema e         Testes            Alta
             registo de falhas.
 BK16        Refatoração de código, ajustes finos e             Desenvolvimento   Média
             correções de erros identificados.
 BK17        Elaboração, revisão e formatação do                Documentação      Alta
             relatório técnico final de extensão.
 BK18        Organização e execução do plano de                 Testes            Média
             validação do protótipo com utilizadores.
 BK19        Revisão geral do projeto, documentação de          Qualidade         Alta
             código e preparação para o GitHub.
 BK20        Preparação dos slides, ensaios e                   Documentação      Média
             alinhamento para a apresentação final.
                           Fonte: elaborado pelo grupo, 2026.



Para a execução prática do projeto, os itens do backlog foram distribuídos e
organizados de forma cronológica em cinco sprints de desenvolvimento, com o


---

### Página 30 de 45


objetivo de garantir entregas contínuas e incrementais, conforme apresentado no
Quadro 10.


Quadro 10 — Planejamento das Sprints do SIMAD

 Sprint       Atividades                                                    Itens do Blacklog
 Sprint 1     Requisitos, fluxo de ocorrências, protótipos de tela,         BK01, BK02,
              modelagem e diagramação inicial do banco de dados.            BK03, BK04, BK05
 Sprint 2     Arquitetura do sistema, ambiente de desenvolvimento,          BK06, BK07,
              login, cadastro/consulta de ocorrências e integração          BK08, BK09, BK10
              front/back-end.
 Sprint 3     Atualização de status, regras de risco (R1-R4), mapa          BK11, BK12, BK13,
              interativo, sistema de notificações, testes e tratamento      BK14, BK15
              de erros.
 Sprint 4     Correções de falhas, plano de validação com cenários          BK16, BK17, BK18
              reais, escrita do relatório técnico e publicação no GitHub.
 Sprint 5     Revisão geral da qualidade, confecção dos slides,             BK19, BK20
              ensaios da equipe e apresentação final do projeto.
                               Fonte: elaborado pelo grupo, 2026.




5.3. ​ Organização da Equipe

O Quadro 11 apresenta descreve as funções dos integrantes, responsabilidades e
divisão das atividades.



Quadro 11 — Distribuição de Responsabilidades por Integrante

 Integrante         Responsabilidades
 Taíssa             Levantamento e validação de requisitos; modelagem inicial do banco de
                    dados; integração entre front-end, back-end e banco de dados;
                    implementação das regras de negócio e tratamento de erros; simulação
                    de uso do sistema com cenários reais.
 Maria Clara        Diagramação do projeto; configuração do ambiente de desenvolvimento;
                    implementação do módulo de autenticação e controle de acesso;
                    integração com o mapa interativo; apoio na elaboração do relatório
                    técnico.
 Hiandra            Diagramação do projeto; apoio na configuração do ambiente de
                    desenvolvimento; classificação de risco das ocorrências (R1 a R4);
                    elaboração do relatório técnico principal.


---

### Página 31 de 45


 Letícia            Criação dos protótipos de alta fidelidade; planejamento da arquitetura
                    do sistema; integração entre front-end, back-end e banco de dados;
                    implementação da atualização de status; execução de ajustes e
                    correções de falhas.
 Jeyson             Desenvolvimento das funções de cadastro e consulta de ocorrências;
                    implementação do sistema de notificações; estruturação e execução do
                    plano de validação do sistema com usuários.
                              Fonte: elaborado pelo grupo, 2026.




5.4. ​ Ferramentas Utilizadas

O   Quadro     12       apresenta   as   ferramentas      e   tecnologias   utilizadas   no
desenvolvimento.


Quadro 12 — Ferramentas e Tecnologias do Projeto

 Ferramenta                 Finalidade
 HTML5, CSS3,               Front-end do MVP, sem frameworks pesados, com Leaflet para mapas
 JavaScript (Vanilla)       e Chart.js para gráficos.
 PHP                        Back-end do MVP, responsável pela lógica de negócio e integração
                            com o banco de dados.
 HostGator                  Hospedagem do MVP — escolhida pelo baixo custo operacional e
                            facilidade de implantação.
 Python 3.11+ / FastAPI     Stack prevista para a versão escalável do sistema, com performance
 (planejado)                assíncrona e documentação automática (Swagger).
 Azure SQL Database         Banco de dados relacional gerenciado previsto para a versão em
 (planejado)                nuvem, com backup automático e alta disponibilidade.
 JWT (JSON Web              Autenticação stateless com access token (30 min) e refresh token (7
 Token)                     dias).

 GitHub                     Controle de versão, armazenamento do código e colaboração entre
                            integrantes.
 Figma / Lovable            Prototipação das interfaces e planejamento da experiência do usuário.
 DBeaver                    Modelagem, visualização e gerenciamento do banco de dados.
 Google Sheets              Gerenciamento do backlog, planejamento das sprints e
                            acompanhamento de atividades.
 Draw.io                    Elaboração de diagramas, fluxos e modelagens conceituais.
                              Fonte: elaborado pelo grupo, 2026.


---

### Página 32 de 45


6. ​   ELABORAÇÃO DOS PROTÓTIPOS



6.1. ​ Fluxos de Usuário

Os fluxos de usuário foram definidos para os três perfis do SIMAD: Morador,
Agente da Defesa Civil e Administrador. A seguir, descrevem-se os fluxos
principais priorizados para o MVP.

Fluxos do Morador
   ●​ Primeiro acesso e configuração: acesso à plataforma → cadastro/login →
      definição do bairro → seleção de tipos de alertas → definição de canais de
      notificação → painel principal.
   ●​ Recebimento de alerta: notificação recebida → abertura do alerta →
      visualização do nível de risco, área afetada e validação → consulta às
      orientações de segurança.
   ●​ Registro de ocorrência: acesso a 'Reportar ocorrência' → seleção do tipo
      de evento → indicação da localização → descrição e fotos (opcional) →
      envio e geração de protocolo → acompanhamento do status.


Fluxos da Defesa Civil (Agente)
   ●​ Acesso ao painel: autenticação com credenciais institucionais →
      dashboard operacional.
   ●​ Triagem de ocorrências: fila de ocorrências → filtragem por
      tipo/região/prioridade → análise detalhada → classificação de procedência
      → atualização do status → encerramento ou encaminhamento.
   ●​ Emissão de alerta: acesso a 'Criar alerta' → seleção da região afetada →
      definição do nível de risco → inserção da mensagem e orientações →
      publicação e registro no histórico.
   ●​ Monitoramento situacional: acesso ao painel situacional → visualização de
      dados via APIs externas → análise cruzada com ocorrências → decisão
      sobre alertas ou boletins.


Fluxos do Administrador
   ●​ Configuração territorial: cadastro/edição de bairros e setores → registro de
      pontos críticos → salvamento com controle de versão.
   ●​ Gestão de usuários: criação/edição/desativação de usuários → definição
      de perfis e permissões → registro em log de auditoria.
   ●​ Gestão de integrações: cadastro de APIs externas → inserção de
      credenciais → teste de integração → monitoramento de funcionamento.


---

### Página 33 de 45


6.2. ​ Apresentação dos Protótipos

Os protótipos de interface do sistema foram desenvolvidos utilizando as
ferramentas Figma e Lovable, cobrindo integralmente as jornadas mapeadas para
os usuários do MVP. O escopo de telas projetadas engloba a página de
boas-vindas, telas de login e cadastro, definição de região, painel do morador,
central de alertas, detalhe do alerta, registro de ocorrência, acompanhamento de
protocolo, dashboard operacional do agente, fila de ocorrências, criação de alerta
e painel situacional.

A evolução dessas interfaces reflete o amadurecimento dos requisitos de negócio
e a transição de um sistema genérico para uma plataforma especializada no
ecossistema da Defesa Civil. Para evidenciar esse processo metodológico de
design, detalha-se a seguir o mapeamento comparativo entre as versões iniciais e
os modelos homologados para as três principais vertentes funcionais da
aplicação.


---

### Página 34 de 45


      Figura 6 — Protótipo Inicial da Tela de Registro de Ocorrência (Interface Genérica)




                             Fonte: elaborado pelo grupo, 2026.




Versão Inicial

O sistema operava sob um perfil genérico de usuário, sem distinção de
permissões ou recursos específicos para a população. O registro de localização
exigia a inserção manual de dados técnicos de latitude e longitude, o que reduzia
a usabilidade e aumentava a margem de erro do cidadão. Adicionalmente, não
havia suporte para anexos visuais.


---

### Página 35 de 45


  Figura 7 — Protótipo Homologado da Tela de Registro de Ocorrência com Upload de Mídias e
                                Geolocalização Automatizada




                             Fonte: elaborado pelo grupo, 2026.



Versão Final

Implementou-se a separação do perfil exclusivo do "Morador". A captura da
localização foi otimizada por meio da integração com a API do ViaCEP para
busca automatizada por endereço, bem como o desenvolvimento do botão "Usar
minha localização atual", acionando o GPS do dispositivo. Por fim, viabilizou-se o
upload de mídias integrado ao diretório de armazenamento do servidor,
permitindo que o morador anexe fotos comprobatórias do desastre diretamente no
ato do registro da ocorrência.


---

### Página 36 de 45


     Figura 8 — Protótipo Inicial da Mesa de Operações (Listagem Reativa de Chamados)




                            Fonte: elaborado pelo grupo, 2026.




Versão Inicial

A interface apresentava apenas uma listagem simplificada das ocorrências
subdivididas por estados (recentes, em andamento, risco alto e resolvidas). A
visualização cartográfica dependia da navegação para uma aba externa de
"monitoramento", impossibilitando o cruzamento ágil de dados na mesma tela.
Não existiam recursos analíticos de dados estruturados.


---

### Página 37 de 45


   Figura 9 — Protótipo Homologado do Dashboard Gerencial com Gráficos Analíticos e Mapa
                                         Integrado




                             Fonte: elaborado pelo grupo, 2026.




Versão Final

A mesa de operações foi unificada em um Dashboard Gerencial robusto.
Utilizando a biblioteca Chart.js, foram incorporados três painéis analíticos
dinâmicos: indicadores de nível de ocorrências segregados por tipo, gráfico em
formato de pizza mapeando a volumetria de chamados por bairro e um gráfico de
linha temporal demonstrando a evolução das ocorrências nos últimos 7 dias. O
mapa interativo foi embutido diretamente na tela centralizada de gestão
operacional.


---

### Página 38 de 45


Versão Inicial

O sistema não possuía nenhum mecanismo nativo focado em prevenção ou
alertas governamentais. A única ação realizável por agentes de controle na
interface inicial era o cadastro reativo de uma "nova ocorrência".



   Figura 10 — Interface de Emissão de Alerta Preventivo com Seleção de Bairros e Disparo
                                         Multicanal




                             Fonte: elaborado pelo grupo, 2026.




Versão Final

Consolidou-se a funcionalidade autônoma de "Emitir Alerta". A interface final foi
projetada contendo campos para a definição de: título do alerta, descrição
detalhada do evento, nível de severidade (risco), data e horário limite de validade


---

### Página 39 de 45


e seleção multiponto dos bairros afetados. Visando à comunicação multicanal
integrada na arquitetura, adicionou-se uma seção de checkboxes para a escolha
dos vetores automatizados de envio (notificação em massa via Push Firebase,
SMS Twilio e e-mail SendGrid).



6.3. ​ Decisões de Design

   ●​ As decisões de design do SIMAD foram orientadas pela necessidade de
      criar uma interface simples, legível e adequada ao uso em situações
      operacionais. Por esse motivo, o sistema prioriza telas objetivas, com
      informações organizadas e poucos elementos visuais desnecessários.

   ●​ A paleta de cores foi definida com base nos níveis de alerta, utilizando
      amarelo para atenção, laranja para alerta e vermelho para emergência.
      Essa escolha facilita a identificação rápida da gravidade das situações
      apresentadas no sistema.

   ●​ A interface também foi planejada para funcionar em diferentes dispositivos,
      especialmente smartphones, considerando que parte do uso poderá
      ocorrer em campo. Além disso, foram adotados critérios de acessibilidade,
      como contraste adequado e textos legíveis, buscando facilitar a utilização
      por diferentes perfis de usuários.

   ●​ Outro ponto importante foi a adoção de mapas interativos, permitindo a
      visualização territorial das ocorrências e pontos críticos. Essa
      funcionalidade contribui para uma leitura mais clara da situação e auxilia os
      agentes na tomada de decisão.


---

### Página 40 de 45


7. ​      VALIDAÇÃO DOS PROTÓTIPOS
A validação do protótipo foi planejada para verificar a usabilidade, a clareza dos
fluxos e a aderência do sistema ao escopo do MVP. Para isso, foram definidos
testes com tarefas orientadas, questionário de avaliação e observação direta da
interação dos participantes com o sistema.

Nos testes de usabilidade, os participantes deverão executar ações como
registrar uma ocorrência, consultar chamados cadastrados, atualizar status e
interpretar a classificação de risco. Durante a execução, serão observados pontos
de dificuldade, dúvidas de navegação e tempo necessário para concluir cada
tarefa.

Após os testes, será aplicado um questionário simples, com escala de avaliação e
campo para comentários, a fim de identificar a percepção dos usuários sobre
facilidade de uso, clareza das informações e utilidade das funcionalidades
apresentadas.

A validação será realizada em dois momentos: internamente, com integrantes do
grupo, para identificar falhas técnicas e inconsistências; e operacionalmente, com
agentes da Defesa Civil ou usuários com perfil compatível, para avaliar a
proximidade do protótipo com o contexto real de uso.


7.2. Resultados Esperados

Como a validação ainda está em andamento, os resultados apresentados são
estimativas baseadas nos critérios definidos para o MVP. Espera-se que o registro
de uma ocorrência seja concluído em até 2 minutos e que, pelo menos, 80% dos
participantes consigam executar as principais tarefas sem auxílio externo.

Também se espera que a média de satisfação dos usuários seja igual ou superior
a 8,0 em uma escala de 0 a 10, além de boa compreensão do fluxo de status das
ocorrências. Esses indicadores permitirão avaliar se o protótipo está adequado
para continuidade do desenvolvimento.


---

### Página 41 de 45


7.3. Melhorias Propostas

A partir dos fluxos modelados e das validações internas, foram identificadas
melhorias para versões futuras do SIMAD. Entre elas, destacam-se a integração
com APIs meteorológicas externas, a automação dos gatilhos de alerta, a
implementação de notificações por SMS, e-mail ou push e o aperfeiçoamento dos
relatórios gerenciais.

Também são propostas melhorias estruturais, como a evolução da arquitetura
para FastAPI, uso de banco de dados em nuvem e reforço dos mecanismos de
segurança e auditoria. Para ampliar o uso em campo, recomenda-se ainda o
desenvolvimento de uma versão PWA ou mobile, além da criação de checklists
digitais para vistorias operacionais.

Essas melhorias não comprometem o escopo inicial do MVP, mas indicam
caminhos para tornar o sistema mais completo, escalável e adequado ao uso
contínuo pela Defesa Civil.


---

### Página 42 de 45


8. ​   CONSIDERAÇÕES FINAIS
O desenvolvimento do SIMAD, no âmbito do Projeto de Extensão III, permitiu
aplicar conhecimentos do curso de Análise e Desenvolvimento de Sistemas em
uma demanda real da administração pública. Ao longo do projeto, a equipe
realizou levantamento de requisitos, modelagem de dados, definição de regras de
negócio, prototipação de interfaces, organização do backlog, planejamento das
sprints e desenvolvimento do MVP.

Entre os principais resultados, destacam-se a definição dos requisitos funcionais e
não funcionais, a modelagem dos fluxos operacionais, a criação dos protótipos
das telas principais e a implementação inicial do sistema com HTML5, CSS3,
JavaScript Vanilla e PHP. Também foi prevista uma arquitetura evolutiva, com
possibilidade de migração futura para FastAPI e banco de dados em nuvem.

As principais dificuldades envolveram a complexidade do contexto da Defesa
Civil, a limitação de tempo para validações com usuários reais e a dependência
de integrações externas para funcionalidades mais avançadas, como alertas
automáticos baseados em dados meteorológicos. Para lidar com esses desafios,
a equipe organizou as atividades em sprints, distribuiu responsabilidades e
priorizou as funcionalidades essenciais do MVP.

O projeto demonstrou a viabilidade do SIMAD como ferramenta de apoio à
organização das ocorrências, ao acompanhamento dos atendimentos e à
visualização   de     informações   operacionais.   Embora   ainda   dependa    de
aperfeiçoamentos, a solução apresenta potencial para contribuir com a
modernização dos processos da Defesa Civil de Campo Limpo Paulista.

Como próximos passos, recomenda-se concluir a validação do MVP com usuários
reais, aprimorar os relatórios, fortalecer os mecanismos de segurança, integrar
fontes meteorológicas externas e evoluir a arquitetura do sistema para uma
estrutura mais escalável. Dessa forma, o SIMAD poderá avançar de protótipo
acadêmico para uma solução mais completa de apoio à gestão municipal de
riscos e desastres.


---

### Página 43 de 45


REFERÊNCIAS

BRASIL. Centro Nacional de Monitoramento e Alertas de Desastres Naturais.
Manual Técnico de Monitoramento e Alertas. Brasília: CEMADEN, 2019.
Disponível                                                                          em:
https://www.defesacivil.se.gov.br/wp-content/uploads/2019/05/Manual-Cemaden.p
df. Acesso em: 06 jun. 2026.

BRASIL. Instituto Nacional de Meteorologia. Dados meteorológicos e avisos
especiais. Brasília: INMET, 2025. Disponível em: https://portal.inmet.gov.br/.
Acesso em: 02 jun. 2026.

BRASIL.      Organização   das   Nações    Unidas      no    Brasil.    Objetivos   de
Desenvolvimento       Sustentável    (ODS).    Brasília,     2022.     Disponível   em:
https://brasil.un.org/pt-br/sdgs. Acesso em: 29 mar. 2026.

FASTAPI. FastAPI documentation. Disponível em: https://fastapi.tiangolo.com/.
Acesso em: 03 jun. 2026.

KRUG, Steve. Não me faça pensar: uma abordagem de bom senso à
usabilidade na web. Rio de Janeiro: Alta Books, 2014.

LEAFLET. Leaflet: an open-source JavaScript library for mobile-friendly interactive
maps. Disponível em: https://leafletjs.com/. Acesso em: 03 jun. 2026.

MICROSOFT. Documentação do Azure SQL Database. Microsoft Learn.
Disponível      em:    https://learn.microsoft.com/pt-br/azure/azure-sql/database/.
Acesso em: 03 jun. 2026.

MICROSOFT. Documentação do Serviço de Aplicativo do Azure. Microsoft
Learn. Disponível em: https://learn.microsoft.com/pt-br/azure/app-service/. Acesso
em: 03 jun. 2026.

PRESSMAN, Roger S.; MAXIM, Bruce R. Engenharia de software: uma
abordagem profissional. 8. ed. Porto Alegre: AMGH, 2016.

PYTHON SOFTWARE FOUNDATION. Python 3 documentation. Disponível em:
https://docs.python.org/3/. Acesso em: 06 jun. 2026.


---

### Página 44 de 45


SIMAD. MVP — Sistema Integrado de Monitoramento e Alerta de Desastres.
GitHub Pages, 2026. Disponível em: https://simadac.github.io/MVP/. Acesso em:
11 jun. 2026.

SIMAD. Sistema Integrado de Monitoramento e Alerta de Desastres.
Repositório     do      projeto.     GitHub,       2026.     Disponível   em:
https://github.com/simadac/SIMAD. Acesso em: 11 jun. 2026.

SOMMERVILLE, Ian. Engenharia de software. 10. ed. São Paulo: Pearson,
2019.

SQLALCHEMY.          SQLAlchemy         documentation.       Disponível   em:
https://docs.sqlalchemy.org/. Acesso em: 02 jun. 2026.


---

### Página 45 de 45


APÊNDICES E ANEXOS


Apêndice A — Critérios de Aceitação do SIMAD


Código        Condição de Aceitação
CA01          O sistema deve permitir cadastro com e-mail único; tentativa de duplicata
              deve retornar erro.
CA02          O sistema deve registrar ocorrências com protocolo único e status inicial
              'Recebida'.
CA03          Toda alteração de status deve ser registrada no histórico com usuário,
              data/hora e observação.
CA04          Cada usuário deve acessar apenas funcionalidades permitidas ao seu
              perfil; acessos indevidos devem ser bloqueados.
CA05          Alertas devem conter severidade, região de abrangência e período de
              validade.
CA06          Avaliações só podem ser realizadas após status 'Concluída'; apenas uma
              avaliação por ocorrência.
                           Fonte: elaborado pelo grupo, 2026.




Apêndice B — Indicadores de Sucesso (KPIs)


Indicador                          Meta                Fórmula
Tempo médio de resposta            < 15 min            Soma dos tempos / nº de
(ocorrências urgentes)                                 ocorrências urgentes
Tempo médio de resolução           < 48 horas          Soma dos tempos / nº de
                                                       ocorrências resolvidas
Taxa de aprovação                  > 80%               (Aprovadas / Total) × 100
Satisfação média dos moradores     > 4,0 / 5,0         Soma das notas / nº de avaliações
Usuários ativos mensais            > 500               Contagem de usuários com login
                                                       no mês
Alertas emitidos por mês           >5                  Contagem de alertas no período
(período crítico)
                           Fonte: elaborado pelo grupo, 2026.