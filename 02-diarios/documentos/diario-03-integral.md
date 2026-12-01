# Diário de Bordo 3 - SIMAD 28_08

> **Versão textual integral para consulta pública.** Preserva o conteúdo textual do arquivo acadêmico recebido, na ordem das páginas. Elementos visuais, como tabelas complexas, podem não manter a diagramação original. Identificadores pessoais e internos são ocultados quando identificados automaticamente. O PDF original permanece com a equipe.



---

### Página 1 de 3


Diário de Bordo - S3

 Data:                       28/08

 Nome do Projeto:            SIMAD - Sistema Integrado de Monitoramento e Alerta de
                             Desastres

 Nome do(s)                  Hiandra Evellyn Ferreira Bispo
 Integrante(s):              Jeyson Cândido Alves
                             Letícia Brondi Carvalheiro
                             Maria Clara Ferreira Lima
                             Taíssa De Pieri Ribeiro De Souza


1. O que planejamos fazer nesta semana?

Concluir a transição do SIMAD para o Laravel, validar a estabilidade dos fluxos principais no
ambiente atualizado, ajustar a organização interna da documentação e de QA com base no
backlog MoSCoW, além de elaborar a ata da Sprint Review 1, produzir o vídeo de
validações e preparar a apresentação da semana.

2. O que efetivamente foi feito?

Nesta semana, a migração completa do SIMAD para a arquitetura em Laravel 13 foi
concluída e disponibilizada com sucesso em ambiente de produção na HostGator. Todas as
etapas de infraestrutura foram finalizadas com a liberação do acesso SSH, incluindo a
instalação do Composer e de dependências, a geração da chave da aplicação, o ajuste de
caches de produção e o apontamento do domínio oficial. O funcionamento no banco de
dados real foi validado com a preservação integral das 18 tabelas legadas e dos registros
de acesso e ocorrências, garantindo ainda a manutenção de um backup de segurança do
sistema anterior para eventual rollback.

Com essa entrega, todas as funcionalidades prioritárias (Must Have) do MVP — como login,
registro de ocorrências, triagem, histórico, alertas e o mapa interativo básico — foram
testadas e validadas em uso real. A ATA da Sprint Review 1 e o material de apresentação
da semana foram elaborados, a estrutura de testes de QA foi formalizada e a gestão do
projeto no SharePoint e Kanban foi alinhada às novas atribuições da equipe. ​




3. Obstáculos/impedimentos encontrados

    -​ Técnicos
Necessidade de manter total compatibilidade com as 18 tabelas do banco de dados MySQL
([IDENTIFICADOR INTERNO OCULTADO]) hospedado na HostGator, o que impede o uso de comandos destrutivos do
Laravel (migrate:fresh ou db:wipe) e exige alterações puramente incrementais.

   -​    Organizacional (equipe, tempo, parceiro, etc…)


---

### Página 2 de 3


Não foram identificados impedimentos organizacionais relevantes.




4. Decisões tomadas

Ficou definido que os ajustes de arquitetura e migrações serão estritamente incrementais,
em conformidade com o guia de migração. As funções e tarefas de cada integrante foram
formalmente mapeadas e atribuídas no backlog do GitHub. Também ficou estabelecido que
o objetivo principal da próxima etapa será consolidar o SIMAD no ambiente Laravel,
validando os fluxos essenciais através do QA e da correção contínua de bugs.

5. Atividades realizadas e Horas dedicadas por integrante


 Integrante               Horas      Tarefas realizadas

 Taissa                   2          Migração da estrutura do Backend para o Laravel 13
                                     e configuração dos pacotes e rotas

 Leticia                  2          Migração e adequação da estrutura do Frontend para
                                     o novo ambiente em Laravel

 Maria                    2          Estruturação do plano de testes para o novo
                                     ambiente e validação dos fluxos.

 Hiandra                  2          Atualização da documentação e apoio ao QA

 Jeyson                   2          Apoio técnico na migração do Backend, organização
                                     do SharePoint e alinhamento do backlog no Kanban



6. Próximos passos (para o próximo encontro)

Corrigir os erros identificados e testar o sistema. A equipe focará em consolidar o SIMAD no
Laravel, validar os fluxos essenciais no novo ambiente e concluir as pendências obrigatórias
do MVP. Após a realização dos testes de garantia de qualidade e a validação das
correções, a equipe avançará para a implementação dos itens classificados como Should
Have.

7. Preciso de orientação do professor sobre:

Orientações sobre as melhores práticas para a execução de testes integrados e validação
dos fluxos essenciais do MVP após esta etapa de migração para o ambiente Laravel.

8. Observações gerais

A migração conjunta do frontend e do backend fortaleceu a estrutura do SIMAD no
ambiente Laravel 13, consolidando a estabilidade da aplicação em produção na HostGator.


---

### Página 3 de 3


O planejamento organizacional segue sendo: a migração e desenvolvimento do backend
sob responsabilidade de Taíssa; a correção contínua de bugs e adequação do frontend com
Letícia; a liderança de QA e condução dos testes com Maria; a gestão da documentação
técnica e apoio às rotinas de QA com Hiandra; e a sustentação do backend, gestão do
SharePoint e alinhamento do Kanban com Jeyson. A equipe estabelece um fluxo de
trabalho eficiente e alinhado. Essa divisão de responsabilidades assegura maior agilidade
para validar as correções, finalizar os testes do MVP e garantir uma base sólida para a
execução das Sprints 2 a 8 sem pendências técnicas.