# SIMAD_Lista_de_Priorizacao_MoSCoW_Laravel_Seguranca_Should_Have(2)

> **Versão textual integral para consulta pública.** Preserva o conteúdo textual do arquivo acadêmico recebido, na ordem das páginas. Elementos visuais, como tabelas complexas, podem não manter a diagramação original. Identificadores pessoais e internos são ocultados quando identificados automaticamente. O PDF original permanece com a equipe.



---

### Página 1 de 3


Lista de Priorização MoSCoW

 Data:                              31/07/2026

 Nome do Projeto:                   SIMAD - Sistema Integrado de Monitoramento e Alerta de
                                    Desastres

 Nome do(s) Integrante(s):          Hiandra Evellyn Ferreira Bispo
                                    Jeyson Cândido Alves
                                    Letícia Brondi Carvalheiro
                                    Maria Clara Ferreira Lima
                                    Taíssa De Pieri Ribeiro De Souza


Repositório do Projeto

 Link(s) do(s)                      https://github.com/simadac/SIMAD.githttps://github.com/
 repositório(s):                    simadac/MVP.git

 Link do GitHub Project             https://github.com/users/simadac/projects/2
 com o backlog das
 atividades do semestre:




Must Have (obrigatório para o MVP)
   #     Funcionalidade / recurso                               Justificativa
                                                                Valor para o projeto

   1     Migração do código atual para Laravel na               Padroniza a arquitetura, facilita a manutenção e
         HostGator, mantendo o banco MySQL/MariaDB e            deve preservar as funções já implantadas, com
         os dados existentes                                    backup e possibilidade de retorno à versão anterior.

   2     Registro de ocorrência pelo morador com protocolo,     É o fluxo central do SIMAD e permite comunicar
         geolocalização e validação dos dados                   situações de risco à Defesa Civil de forma
                                                                padronizada e confiável.

   3     Consulta, triagem, atualização de status e histórico   Permite ao morador acompanhar o chamado e ao
         da ocorrência conforme o perfil do usuário             agente analisar, atender e encerrar cada ocorrência
                                                                com rastreabilidade.

   4     Criação de alertas manuais pelo agente e               Entrega a função essencial de comunicação
         visualização de alertas ativos pelo morador            preventiva entre a Defesa Civil e a população.

   5     Mapa interativo básico com ocorrências e alertas       Apresenta espacialmente os eventos e apoia a
         ativos                                                 rápida compreensão da situação operacional.




Should Have (importante, mas não bloqueante)
   #     Funcionalidade / recurso                               Justificativa
                                                                Motivo de não ser Must


---

### Página 2 de 3


1    Melhoria da autenticação do login e do controle de    É importante para proteger contas, rotas e ações,
     acesso por perfis (morador, agente e administrador)   mas o MVP pode manter temporariamente o login
                                                           atual enquanto a autenticação em Laravel é
                                                           aperfeiçoada.

2    Reforço da segurança da aplicação em produção         Inclui credenciais fora do código, proteção CSRF,
                                                           validação no servidor, sessões seguras, limitação
                                                           de tentativas e proteção de arquivos sensíveis;
                                                           pode ser concluído após a migração funcional.

3    Upload seguro de fotos nas ocorrências                As imagens melhoram a avaliação, mas precisam
                                                           de validação de tipo e tamanho, nomes seguros e
                                                           armazenamento controlado.

4    Recuperação de senha e verificação do e-mail do       Aumenta a segurança e reduz o suporte manual,
     usuário                                               embora o login básico possa funcionar sem esses
                                                           recursos inicialmente.

5    Logs de auditoria para login e ações críticas         Facilita identificar acessos, alterações de status,
                                                           criação de alertas e possíveis falhas, sem bloquear
                                                           o funcionamento básico.

6    Testes automatizados dos fluxos críticos              Reduz regressões na migração para Laravel,
                                                           principalmente em login, permissões, ocorrências e
                                                           alertas.

7    Monitoramento de erros, disponibilidade e rotina de   Melhora a continuidade do serviço, mas pode ser
     backup do banco                                       implantado gradualmente após a versão principal
                                                           estar estável.

8    Dashboard operacional com indicadores, gráficos e     Aumenta a capacidade de análise, porém os fluxos
     estatísticas                                          essenciais funcionam por meio das listas e dos
                                                           registros.

9    Integração de dados meteorológicos e hidrológicos     É importante para a prevenção, mas o MVP pode
     com gatilhos automáticos de alerta                    operar temporariamente com alertas criados
                                                           manualmente.

10   Camadas de áreas de risco R3/R4 e pontos críticos     Qualifica a análise territorial, mas o mapa básico já
     no mapa                                               permite validar o MVP.

11   Designação de equipe ou responsável pela              Melhora a organização interna, mas o atendimento
     ocorrência                                            pode ser acompanhado inicialmente sem atribuição
                                                           automatizada.

12   Notificações externas por push, SMS ou e-mail         Amplia o alcance dos alertas, porém o usuário
                                                           ainda pode consultá-los diretamente na plataforma
                                                           web.


---

### Página 3 de 3


Could Have (desejável, se sobrar tempo)
   #    Funcionalidade / recurso                               Observação
   1    Autenticação em dois fatores para agentes e            Eleva a proteção das contas privilegiadas, mas
        administradores                                        pode ser incluída após a autenticação principal
                                                               estar consolidada.

   2    Chat entre morador e agente                            Pode facilitar esclarecimentos, mas não é
                                                               necessário para validar o registro e o
                                                               acompanhamento das ocorrências.

   3    Exportação de relatórios em PDF e CSV                  Recurso útil para gestão e prestação de contas,
                                                               indicado para uma versão posterior.

   4    Avaliação do atendimento pelo morador                  Pode gerar indicadores de satisfação, mas não
                                                               interfere na execução do fluxo principal.

   5    Filtros avançados, pesquisa histórica e preferências   Aprimoramentos de usabilidade que podem entrar
        personalizadas                                         caso haja tempo após os fluxos essenciais.

   6    Modo PWA com funcionamento parcial em conexão          Pode melhorar o uso em campo, mas exige
        instável                                               estratégia própria de cache, sincronização e
                                                               tratamento de conflitos.



Won't Have (fora do escopo deste MVP)
   #    Funcionalidade / recurso                               Motivo da Exclusão
   1    Controle direto de equipamentos físicos, como          Exige integração com hardware e infraestrutura
        drones e sirenes                                       específica, ficando fora do alcance deste MVP.

   2    Desenvolvimento de previsão meteorológica própria      O SIMAD apenas consolidará dados produzidos por
                                                               fontes externas; não criará um modelo próprio de
                                                               previsão.

   3    Gestão orçamentária ou financeira da Defesa Civil      Não pertence ao objetivo de monitoramento, alertas
                                                               e gestão de ocorrências definido para o projeto.

   4    Aplicativo móvel nativo para Android e iOS             A prioridade é consolidar a plataforma web
                                                               responsiva; um aplicativo nativo exigiria outro ciclo
                                                               de desenvolvimento.