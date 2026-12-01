# Dados do Projeto de Extensão - SIMAD

> Reprodução pública de todo o texto extraído do documento acadêmico, em sequência de páginas. Matrículas e dados de contato foram ocultados. Elementos gráficos complexos e diagramação original podem diferir do PDF. O PDF original permanece sob guarda acadêmica.



---

### Página 1 de 10


       DADOS DO PROJETO DE EXTENSÃO - SIMAD

Informações do projeto:

INTEGRANTES:
Hiandra Bispo [MATRÍCULA OCULTADA]

Letícia Brondi Carvalheiro [MATRÍCULA OCULTADA]

Taíssa Souza [MATRÍCULA OCULTADA]

Maria Clara Ferreira Lima [MATRÍCULA OCULTADA]

Jeyson Cândido Alves [MATRÍCULA OCULTADA]

1. TEMA DO PROJETO

SIMAD - Sistema Integrado de Monitoramento e Alerta de Desastres

Plataforma tecnológica desenvolvida para a Defesa Civil de Campo Limpo Paulista - SP, que
conecta moradores e agentes públicos para o monitoramento, reporte e gestão de ocorrências
relacionadas a desastres naturais e emergências urbanas.

O sistema permite:

   •   Registro de ocorrências pelos moradores (com fotos, localização e nível de urgência)
   •   Gestão e aprovação de chamados pelos agentes da Defesa Civil
   •   Emissão de alertas georreferenciados para a população
   •   Acompanhamento em tempo real do status das ocorrências


---

### Página 2 de 10


2. ODS (OBJETIVOS DE DESENVOLVIMENTO SUSTENTÁVEL)

ODS      Descrição                 Relação com o projeto

                                   O SIMAD torna as cidades mais seguras e
         Cidades e Comunidades
ODS 11                             resilientes a desastres, melhorando a resposta a
         Sustentáveis
                                   emergências e reduzindo riscos

                                   O projeto utiliza tecnologia e inovação para
         Indústria, Inovação   e
ODS 9                              modernizar a infraestrutura de monitoramento e
         Infraestrutura
                                   resposta da Defesa Civil

                                   O sistema auxilia no monitoramento de eventos
         Ação Contra a Mudança
ODS 13                             climáticos extremos (enchentes, deslizamentos,
         Global do Clima
                                   ventos fortes) e na emissão de alertas preventivos


---

### Página 3 de 10


3. DADOS NECESSÁRIOS

Dados quantitativos:


                                                                            Unidade          de
 Dado                        Descrição
                                                                            Medida

 Número de ocorrências                                                      Quantidade
                             Total de chamados abertos pelos moradores
 registradas                                                                (unidades)

 Tempo      médio       de Tempo entre a abertura e o primeiro
                                                                            Horas / Minutos
 resposta                  atendimento da Defesa Civil

 Taxa de aprovação de        Percentual de chamados aprovados versus
                                                                            Percentual (%)
 ocorrências                 rejeitados

 Número     de     alertas                                                  Quantidade
                             Total de alertas publicados no período
 emitidos                                                                   (unidades)

                             Número de moradores e agentes cadastrados      Quantidade
 Usuários ativos
                             e ativos                                       (unidades)

 Tempo     médio        de Tempo entre a abertura e a conclusão da
                                                                            Dias / Horas
 resolução                 ocorrência

                             Distribuição dos tipos de ocorrência (árvore
 Ocorrências por tipo                                                       Percentual (%)
                             caída, alagamento, etc.)

 Ocorrências por bairro      Distribuição geográfica das ocorrências        Percentual (%)


Dados qualitativos:


 Dado              Descrição                                      Fonte

 Satisfação do Avaliação dos             moradores   sobre    o
                                                                  Escala de 1 a 5 estrelas
 usuário       atendimento

 Feedback dos Percepção dos agentes sobre a usabilidade do
                                                                  Comentários abertos
 agentes      sistema

 Descrição das                                                    Campo de descrição do
               Texto detalhado sobre cada evento
 ocorrências                                                      formulário


---

### Página 4 de 10


Justificativas    Motivos pelos quais ocorrências foram
                                                              Comentários dos agentes
de rejeição       recusadas

Sugestões    de                                               Campo opcional no
                  Recomendações dos usuários para o sistema
melhoria                                                      formulário de avaliação


---

### Página 5 de 10


4. FORMA DE COLETA DOS DADOS

 Dado              Método de Coleta        Instrumento                           Frequência

 Ocorrências
                   Registro automático     Banco de dados do sistema             Contínua
 registradas

 Tempo médio       Cálculo automático      Sistema (data de abertura × data de
                                                                                 Contínua
 de resposta       (timestamps)            primeiro atendimento)

 Taxa      de
                   Agregação de dados      Banco de dados                        Semanal
 aprovação

 Alertas
                   Registro automático     Banco de dados                        Contínua
 emitidos

 Usuários
                   Registro automático     Banco de dados                        Mensal
 ativos

                                                                                 Por
 Avaliação de
                   Formulário integrado    Modal de avaliação pós-resolução      ocorrência
 satisfação
                                                                                 resolvida

 Feedback dos                                                                    Por
                   Formulário opcional     Campo de comentário interno
 agentes                                                                         ocorrência

 Distribuição
                   Georreferenciamento     Coordenadas (lat/lng) no registro     Contínua
 geográfica


Detalhamento dos instrumentos:

1. Registro automático no banco de dados

   •    Cada ocorrência gera um registro com timestamp de criação
   •    Cada atualização de status gera um novo registro com timestamp
   •    Os tempos de resposta são calculados automaticamente

2. Formulário de avaliação do morador

   •    Exibido após a ocorrência ser resolvida
   •    Escala de 1 a 5 estrelas
   •    Campo opcional para comentário

3. Formulário de atualização do agente


---

### Página 6 de 10


   •   Status da ocorrência
   •   Observações para o morador
   •   Comentários internos (não visíveis ao morador)

4. Painel de relatórios

   •   Exportação de dados em CSV
   •   Geração de relatórios PDF
   •   Filtros por período, bairro, tipo de ocorrência


---

### Página 7 de 10


5. JUSTIFICATIVA

Os dados foram escolhidos com base nos seguintes critérios:

 Critério                Justificativa

 Relevância para o       Os dados estão diretamente ligados ao monitoramento de desastres e
 objetivo do projeto     à eficácia da resposta da Defesa Civil

 Viabilidade       de Todos os dados podem ser coletados automaticamente pelo sistema,
 coleta               sem custo adicional ou trabalho manual excessivo

 Capacidade       de
                     Os dados permitem identificar padrões, gargalos e oportunidades de
 gerar      insights
                     melhoria
 acionáveis

 Alinhamento com
                         Os dados refletem KPIs clássicos de serviços públicos (tempo de
 indicadores   de
                         resposta, satisfação, cobertura)
 desempenho

 Possibilidade      de   Dados quantitativos (números, percentuais, tempos) permitem
 análise estatística     análises estatísticas robustas

Por que esses dados específicos?

   •   Tempo de resposta e resolução: Indicadores críticos para um serviço de emergência.
       Segundos salvam vidas.
   •   Taxa de aprovação: Mostra se os moradores estão usando o sistema corretamente ou
       se há necessidade de treinamento.
   •   Avaliação de satisfação: Mede a percepção do usuário sobre a qualidade do serviço
       prestado.
   •   Distribuição geográfica: Permite identificar áreas de maior risco e alocar recursos de
       forma mais eficiente.
   •   Tipos de ocorrência: Ajuda a Defesa Civil a se preparar para os eventos mais comuns.


---

### Página 8 de 10


6. OBJETIVO DA ANÁLISE

O grupo pretende analisar e demonstrar com os dados:

Objetivo geral:

Avaliar a eficácia do SIMAD como ferramenta de comunicação e gestão de emergências,
identificando padrões, gargalos e oportunidades de melhoria no atendimento da Defesa Civil.

Objetivos específicos:


 Objetivo         Pergunta a ser respondida                     Dados envolvidos

 1. Eficiência    O tempo de resposta da Defesa Civil está      Tempo médio de resposta,
 operacional      dentro do esperado?                           tempo médio de resolução

 2. Cobertura     Quais bairros concentram mais ocorrências?    Ocorrências por bairro,
 geográfica       Há correlação com áreas de risco?             georreferenciamento

 3. Satisfação    Os moradores estão satisfeitos com o          Nota    de      avaliação,
 do usuário       atendimento? O que pode ser melhorado?        comentários

 4.    Padrões    Há épocas do ano com maior número de          Ocorrências por data, tipo
 sazonais         ocorrências? (ex: período de chuvas)          de ocorrência

                  Quais são os tipos mais comuns de
 5. Perfil das                                                  Tipos de ocorrência, status
                  ocorrência? Qual a taxa de aprovação por
 ocorrências                                                    de aprovação
                  tipo?

                                                                Usuários ativos, número
 6. Adoção do     Os cidadãos estão utilizando o sistema? A
                                                                de ocorrências ao longo do
 sistema          taxa de cadastros está crescendo?
                                                                tempo


Análises estatísticas pretendidas:


 Análise           Método                              Finalidade

 Tempo médio                                           Entender a      variabilidade    do
                   Média, mediana, desvio padrão
 de resposta                                           atendimento

 Correlação
                   Coeficiente de correlação de        Verificar se ocorrências mais
 entre urgência
                   Pearson                             urgentes são atendidas mais rápido
 e tempo


---

### Página 9 de 10


 Distribuição de
 ocorrências       Histograma, mapa de calor          Identificar áreas críticas
 por bairro

 Evolução                                             Avaliar crescimento do uso do
                   Série temporal, tendência
 temporal                                             sistema

 Satisfação   do
                   Média, moda, percentis             Medir qualidade percebida
 usuário

 Teste        de                                      Comparar tempos de resposta entre
                   Teste t de Student
 hipótese                                             diferentes equipes ou períodos


Exemplos de perguntas que podemos responder:

   1. "O tempo médio de resposta é significativamente menor para ocorrências classificadas
      como 'urgente'?"
   2. "Há diferença estatisticamente significativa no tempo de resposta entre os bairros da
      cidade?"
   3. "A satisfação do usuário aumentou após a implementação do sistema?"
   4. "Qual a probabilidade de uma ocorrência ser resolvida em menos de 24 horas?"


---

### Página 10 de 10


7. INDICADORES DE SUCESSO (KPIs)

Indicador                          Meta         Fórmula

Tempo médio        de   resposta   <       15   Soma dos tempos / nº de ocorrências
(urgente)                          minutos      urgentes

                                                Soma dos tempos / nº de ocorrências
Tempo médio de resolução           < 48 horas
                                                resolvidas

Taxa de aprovação                  > 80%        (Ocorrências aprovadas / Total) × 100

Satisfação média                   > 4.0        Soma das notas / nº de avaliações

Usuários ativos (mensal)           > 500        Contagem de usuários com login no mês

Alertas emitidos (mensal)          >5           Contagem de alertas no período




                                     Equipe SIMAD

                             "Porque segundos salvam vidas"