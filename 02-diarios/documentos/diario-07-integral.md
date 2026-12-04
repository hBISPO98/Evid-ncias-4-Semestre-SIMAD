# Diário de Bordo 7 - SIMAD 25_09

> Versão textual integral para consulta pública. Preserva o conteúdo textual do arquivo acadêmico recebido, na ordem das páginas. Elementos visuais, como tabelas complexas, podem não manter a diagramação original. Identificadores pessoais e internos são ocultados quando identificados automaticamente. O PDF original permanece com a equipa.

---

**Diário de Bordo**

**Data:** 25/09/2026

**Nome do Projeto:** SIMAD - Sistema Integrado de Monitoramento e Alerta de Desastres

**Nome do(s) Integrante(s):** Hiandra Evellyn Ferreira Bispo, Jeyson Cândido Alves, Letícia Brondi Carvalheiro, Maria Clara Ferreira Lima, Taissa De Pieri Ribeiro De Souza

### 1. O que planejamos fazer nesta semana?

Dar continuidade à estruturação operacional da Fase Piloto com a Defesa Civil, definindo as diretrizes de governação de dados, usabilidade e suporte aos agentes. Em paralelo, analisar a viabilidade e os impactos arquiteturais das APIs do Projeto CAMARA (OpenAPI/GSMA) apresentadas pelo Dr. Pedro Gomes (Ericsson) para o ecossistema do SIMAD.

### 2. O que efetivamente foi feito?

Estruturação das regras de separação de dados reais e de testes, polimento refinado da interface em Vue 3, estruturação do canal oficial de suporte aos agentes, definição dos critérios de aceite operacional e gestão de credenciais temporárias. Estudo de viabilidade técnica para a simulação de APIs Open Gateway (Projeto CAMARA). Mapeou-se a viabilidade do uso de contratos OpenAPI sem custos adicionais de infraestrutura, incluindo a simulação de validação de SIM Swap, checagem booleana de localização para conformidade nativa com a LGPD (Privacy-by-Design) e processamento assíncrono de upload de imagens via sistema de filas nativo do Laravel na HostGator.

### 3. Obstáculos/impedimentos encontrados

* **Técnicos:** Não foram identificados impedimentos técnicos relevantes.
* **Organizacional (equipe, tempo, partner, etc…):** Não foram identificados impedimentos organizacionais relevantes.

### 4. Decisões tomadas

Decidiu-se colocar em análise pela equipa a viabilidade técnica e arquitetural de integrar conceitualmente as APIs do Projeto CAMARA (Ericsson) na documentação do projeto (via mocks no Laravel e Middlewares para LGPD).

### 5. Atividades realizadas e Horas dedicadas por integrante

| Integrante | Horas | Tarefas realizadas |
| :--- | :---: | :--- |
| Taissa | 2 | Definição das Regras do Piloto e diretrizes de governação para separação de dados de teste de ocorrências reais |
| Leticia | 2 | Polimento de Usabilidade (UI/UX), ajustes finos no layout e responsividade com base nos feedbacks iniciais antes dos agentes irem para campo |
| Maria | 2 | Estruturação e criação do Canal de Feedback/Suporte (formulário oficial) por onde os agentes reportarão dúvidas e problemas no piloto |
| Hiandra | 2 | Definição dos Critérios de Aceite Operacional e validação dos requisitos mínimos para aprovação formal do piloto |
| Jeyson | 2 | Gestão de Credenciais do Piloto, criação do banco de dados temporário e geração de acessos/senhas dos agentes de teste |

### 6. Próximos passos (para o próximo encontro)

Continuar o processo de correção e estabilização dos bugs na interface, manter a gestão das credenciais e estruturas do piloto para envio futuro aos agentes e dar sequência à avaliação técnica das APIs do Projeto CAMARA na documentação do SIMAD.

### 7. Preciso de orientação do professor sobre:

Considerando que o nosso MVP precisa manter custo zero (HostGator) e foco na simplicidade do monólito, o professor recomenda incluir os mocks e middlewares do Projeto CAMARA já na documentação do projeto atual ou seria mais adequado registrá-los como um requisito de evolução para a fase pós-migração (Azure)?

### 8. Observações gerais

O desenvolvimento e a preparação para o piloto seguem conforme o cronograma. A palestra com a Ericsson agregou reflexões importantes sobre padrões de telecomunicação e privacidade (Privacy-by-Design) que enriquecem o embasamento teórico e arquitetural do projeto.
