# Ficha Resumo do Projeto - V1

> **Versão textual integral para consulta pública.** Preserva o conteúdo textual do arquivo acadêmico recebido, na ordem das páginas. Elementos visuais, como tabelas complexas, podem não manter a diagramação original. Identificadores pessoais e internos são ocultados quando identificados automaticamente. O PDF original permanece com a equipe.



---

### Página 1 de 4


Ficha Resumo do Projeto

    Data:                    24/07/2026

    Nome do Projeto:         Sistema Integrado de Monitoramento e Alerta de
                             Desastres - SIMAD

    Orientador:              Luiz Roberto Albano Junior

    Nome do(s)               Hiandra Evellyn Ferreira Bispo
    Integrante(s):           Jeyson Cândido Alves
                             Letícia Brondi Carvalheiro
                             Maria Clara Ferreira Lima
                             Taíssa De Pieri Ribeiro De Souza




Status Atual do Projeto


O que já foi desenvolvido até agora?


( ) Apenas a ideia
( ) Protótipo em papel/wireframe
( ) Protótipo navegável
( ) Código inicial
(x) Outro: MVP parcial funcional.​
​
O fluxo principal do sistema (registro de ocorrência pelo morador/agente) já está
implementado e rodando em produção (PHP vanilla + MySQL, hospedado na HostGator).
Os demais fluxos previstos no MVP (autenticação, alertas, mapas, dashboards) seguem
em desenvolvimento/consolidação, e os pontos levantados na devolutiva do 3º semestre
ainda não foram incorporados totalmente.


---

### Página 2 de 4


Principais decisões técnicas já tomadas? (stack, arquitetura, plataforma, frameworks,
etc.)


Stack atual (em produção): HTML5, CSS3, JavaScript Vanilla, PHP e MySQL,
hospedados na HostGator (shared hosting).


Consolidação do Back e Front-End: migração da infraestrutura do projeto para o
framework Laravel, atendendo à devolutiva do professor no 3º semestre. O framework
passará a gerenciar o back-end e a estrutura base do front-end, mantendo-se o uso das
tecnologias definidas anteriormente: MySQL para o banco de dados, JWT para
autenticação, Leaflet.js para mapas e Chart.js para gráficos.


Arquitetura: estilo de microsserviços simplificados, com separação lógica em quatro
módulos (usuários, ocorrências, alertas e notificações), pensada para permitir uma futura
migração incremental para Python/FastAPI + Azure SQL Database (fase de
escalonamento, fora do escopo deste semestre).


LGPD: tratamento de dados pessoais (ex.: não exibição de dados pessoais no mapa)
passa a ser um tópico de trabalho ativo neste semestre, não apenas uma regra de negócio
documentada.



Principais riscos ou dúvidas em aberto para este semestre?



    ●​ Viabilidade de executar a migração para Laravel e entregar o MVP funcional
        no prazo do semestre, sem retrabalho excessivo do que já está rodando em
        PHP vanilla.
    ●​ Priorização dos itens da devolutiva (chat entre agentes, validação de
        e-mail/telefone, plano de negócio, tour guiado, chatbot, mensagens de
        erro/sucesso, reordenação das orientações, avaliação da API do Google


---

### Página 3 de 4


      Maps) frente ao tempo disponível.
   ●​ Adequação efetiva à LGPD (minimização de dados, consentimento, controle
      de retenção) dentro do prazo do semestre.



O que funciona e o que ainda não funciona?

  Funcionalidade / recurso                                Status
                                                             (funcional / pendente)


Registro de ocorrência (morador/agente)                  funcional

Autenticação e controle de acesso por perfil             funcional

Atualização/acompanhamento de status da ocorrência       funcional

Emissão de alertas (automático e manual)                 funcional

Módulo de mapas                                          funcional

Dashboards operacionais                                  funcional

Migração para Laravel                                    pendente

Validação de segurança de e-mail e telefone do morador   pendente

Chat entre agentes que atendem a mesma ocorrência        pendente

Plano de negócio estruturado                             pendente

Tour guiado no primeiro acesso do morador                pendente

Mensagens de sucesso/erro com opções de caminho          pendente

Chat-bot para dúvidas técnicas da aplicação              pendente

Protocolos e referências adicionais no projeto           pendente


---

### Página 4 de 4


 Reordenação das orientações ao morador no                  pendente
 acompanhamento

 Verificação/uso das APIs do Google Maps                    pendente

 Conformidade com a LGPD                                    pendente



Objetivo do MVP neste semestre


O que pretendemos entregar ao final do semestre?


A pretensão é entregar o MVP funcional do SIMAD migrado para Laravel, incorporando
os principais pontos da devolutiva do 3º semestre (segurança no cadastro do morador,
comunicação entre agentes, orientação e suporte ao usuário) e as adequações
necessárias à LGPD.


Como será a validação do MVP? (Critérios de aceitação/sucesso)


O MVP final será validado ao atender aos seguintes critérios:


   ●​ Sistema operando em Laravel, com os três perfis de acesso (Morador, Agente,
       Administrador) funcionando de ponta a ponta.
   ●​ Fluxo completo de ocorrência operante: registro → atualização de status →
       encerramento, com histórico de alterações.
   ●​ Emissão de alertas (automática e manual) funcionando e notificando os
       moradores da área afetada.
   ●​ Cadastro de morador com validação de segurança de e-mail e telefone
       implementada.
   ●​ Ao menos um dos itens de comunicação/suporte da devolutiva implementado
       (chat entre agentes, chatbot ou tour guiado).
   ●​ Tratamento de dados pessoais alinhado à LGPD nos pontos críticos (ex.: mapa
       não expõe dados pessoais).