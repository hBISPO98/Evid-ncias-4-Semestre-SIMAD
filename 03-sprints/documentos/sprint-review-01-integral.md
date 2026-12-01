# Sprint Review 1

> **Versão textual integral para consulta pública.** Preserva o conteúdo textual do arquivo acadêmico recebido, na ordem das páginas. Elementos visuais, como tabelas complexas, podem não manter a diagramação original. Identificadores pessoais e internos são ocultados quando identificados automaticamente. O PDF original permanece com a equipe.



---

### Página 1 de 2


Sprint Review


 Data:                            28/08/2026

 Nome do Projeto:                 SIMAD - Sistema Integrado de Monitoramento e Alerta de
                                  Desastres

 Sprint #:                        1

 Nome do(s) Integrante(s):        Hiandra Evellyn Ferreira Bispo;
                                  Jeyson Cândido Alves;
                                  Letícia Brondi Carvalheiro;
                                  Maria Clara Ferreira Lima;
                                  Taíssa De Pieri Ribeiro De Souza



1. O que foi entregue nesta sprint

Nesta sprint, o grupo concluiu a migração do SIMAD para Laravel 13. O projeto foi enviado para a
HostGator, o ambiente com PHP 8.3 foi disponibilizado, o arquivo .env (arquivo de configuração de
ambiente) foi criado, e o banco MySQL/MariaDB e o usuário exclusivo da aplicação foram
configurados. Com a liberação do acesso SSH pela HostGator, o grupo finalizou as etapas que ainda
estavam pendentes: instalação do Composer e das dependências, geração da APP_KEY, ajuste de
permissões e caches de produção, e troca do Document Root para a aplicação Laravel.

O domínio oficial já aponta para o Laravel e a aplicação está em funcionamento em produção. O login
foi validado e os dados e ocorrências do sistema anterior continuam acessíveis, confirmando que a
aplicação está conectada ao banco de dados real. A verificação de compatibilidade do banco confirmou
as 18 tabelas esperadas como compatíveis. Um backup do sistema anterior foi criado antes da troca,
e o site antigo foi mantido no servidor por segurança, permitindo rollback rápido caso necessário.

As funcionalidades de registro de ocorrências, triagem/histórico e alertas já foram validadas em uso
real dentro do novo ambiente Laravel. O mapa interativo básico também foi implementado,
completando todos os itens Must Have planejados para o MVP.


2. Itens do Sprint Backlog


 Item Planejado                       Status (concluído / parcial   Observação
                                      / não iniciado)

                                                                    Projeto, banco de dados, .env,
                                                                    usuário MySQL e backup foram
                                                                    preparados previamente. Com a
 1. Migração do código atual
                                                                    liberação do SSH pela HostGator,
 para Laravel na HostGator,
                                      Concluído                     foi possível concluir a implantação
 mantendo MySQL/MariaDB e
                                                                    em produção. A conexão com o
 os dados existentes.
                                                                    banco real foi validada, com as 18
                                                                    tabelas compatíveis, e o backup do
                                                                    sistema anterior foi preservado.
 2. Registro de ocorrência pelo
 morador com protocolo,                                             Testado e validado em uso real no
                                      Concluído
 geolocalização e validação dos                                     ambiente Laravel em produção.
 dados.
 3. Consulta, triagem,                                              Fluxos testados de ponta a ponta e
                                      Concluído
 atualização de status e                                            validados no novo ambiente.


---

### Página 2 de 2


 histórico da ocorrência
 conforme o perfil do usuário.
 4. Criação de alertas manuais
                                                               Funcionalidade validada após a
 pelo agente e visualização de    Concluído
                                                               implantação em Laravel.
 alertas ativos pelo morador.
                                                               Implementado, completando o
 5. Mapa interativo básico com
                                  Concluído                    último item Must Have pendente do
 ocorrências e alertas ativos.
                                                               MVP.


3. Itens que voltam para o backlog (não concluídos ou novos)

Todos os itens Must Have do MVP foram concluídos e validados nesta sprint. Retornam ao backlog
apenas itens de manutenção contínua e evolução:
      Identificação e correção de eventuais bugs encontrados no uso do sistema em produção.
      Melhorias de interface e responsividade.
      Início da priorização dos itens Should Have do backlog.



4. Ajustes de escopo/prioridade decorrentes deste review
Não houve alteração dos requisitos Must Have definidos para o MVP. Foram reafirmadas as
decisões técnicas: manter Laravel/PHP, preservar o MySQL/MariaDB e os dados existentes, manter
HostGator/cPanel como infraestrutura inicial, e validar os Must Have antes dos Should Have.
Com a conclusão e validação de todos os itens Must Have (migração, registro de ocorrências,
triagem/histórico, alertas e mapa interativo), o MVP está tecnicamente completo. A prioridade
operacional passa a ser manutenção, correção de eventuais bugs e melhorias de
interface/responsividade, com avanço gradual sobre os itens Should Have priorizados no backlog.



5. Encaminhamentos para a próxima sprint
Com todos os itens Must Have concluídos e validados, o objetivo da próxima sprint passa a ser manter
a estabilidade do SIMAD em produção e iniciar o avanço sobre os itens Should Have priorizados.
Concretamente, o grupo deverá:
      Monitorar o sistema em produção e identificar/corrigir eventuais bugs encontrados no uso real.
      Aplicar melhorias pontuais de interface e responsividade.
      Selecionar e priorizar os primeiros itens Should Have do backlog para a próxima sprint.
      Realizar teste de qualidade (QA) após a conclusão de cada bloco/item do backlog, validando
       o funcionamento antes de dar o item como encerrado.
      Seguir um fluxo seguro de publicação (revisar → testar → checar logs em caso de erro), sem
       executar comandos destrutivos no banco de produção.