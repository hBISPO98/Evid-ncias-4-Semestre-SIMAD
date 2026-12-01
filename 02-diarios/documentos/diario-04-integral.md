# Diário de Bordo 4 - SIMAD 04_09

> **Versão textual integral para consulta pública.** Preserva o conteúdo textual do arquivo acadêmico recebido, na ordem das páginas. Elementos visuais, como tabelas complexas, podem não manter a diagramação original. Identificadores pessoais e internos são ocultados quando identificados automaticamente. O PDF original permanece com a equipe.



---

### Página 1 de 2


Diário de Bordo - S4

 Data:                       04/09/2026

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

Nesta semana, a transição do SIMAD para o ambiente de produção na HostGator em
Laravel 13 foi consolidada com sucesso. Toda a infraestrutura — incluindo acesso SSH,
instalação do Composer, dependências e apontamento do domínio oficial — está
plenamente operacional. A conexão com o banco de dados real foi validada com a
preservação integral das 18 tabelas legadas, mantendo o backup de segurança do sistema
anterior para qualquer necessidade de rollback.

3. Obstáculos/impedimentos encontrados

   -​ Técnicos
Ajuste nas sprints mapeadas a fim de manter a integridade com a documentação da
arquitetura Monólito Modular em Laravel.

   -​ Organizacional (equipe, tempo, parceiro, etc…)
Não foram identificados impedimentos organizacionais relevantes.

4. Decisões tomadas

Ficou definido que os reajustes das Sprints e do backlog serão aplicados para alinhar o
planejamento à arquitetura monolítica oficial, garantindo conformidade com o guia de
migração. As funções e tarefas de cada integrante foram formalmente mapeadas e
atribuídas no backlog do GitHub. Também ficou estabelecido que o objetivo principal da
próxima etapa será corrigir os erros identificados — com prioridade nos fluxos essenciais
—, validando o sistema por meio de garantia de qualidade (QA) e correção contínua de
bugs.


---

### Página 2 de 2


5. Atividades realizadas e Horas dedicadas por integrante


 Integrante               Horas      Tarefas realizadas

 Taissa                   2          Migração da estrutura do Backend para o Laravel 13
                                     e configuração dos pacotes e rotas

 Leticia                  2          Migração e adequação da estrutura do Frontend para
                                     o novo ambiente em Laravel

 Maria                    2          Estruturação do plano de testes para o novo
                                     ambiente e validação dos fluxos.

 Hiandra                  2          Atualização da documentação e apoio ao QA

 Jeyson                   2          Apoio técnico na migração do Backend e organização
                                     do SharePoint



6. Próximos passos (para o próximo encontro)

Consolidar a correção dos fluxos de autenticação e autorização base e iniciar a correção e
as alterações necessárias aos caminhos de layout base (shell) e navegação, mantendo a
verificação QA a cada etapa realizada.

7. Preciso de orientação do professor sobre:

Orientações sobre as melhores práticas para a execução de testes integrados e validação
dos fluxos essenciais do MVP após esta etapa de migração para o ambiente Laravel.

8. Observações gerais

A migração conjunta do frontend e do backend fortaleceu a estrutura do SIMAD no
ambiente Laravel 13, consolidando a estabilidade da aplicação em produção na HostGator.
O planejamento segue focado em manter a prioridade nas funcionalidades Must Have,
garantindo o pleno funcionamento e a validação dos fluxos essenciais do sistema.