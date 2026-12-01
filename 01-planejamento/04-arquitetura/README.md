# E03, E06 e E09 — Arquitetura e modelagem

## Componentes documentados
- **Frontend:** Vue 3 + TypeScript, Vite, Vue Router e Pinia
- **Visualização:** Leaflet e Chart.js
- **Backend:** PHP e Laravel, implantados na HostGator
- **Banco:** MySQL/MariaDB — exportação fornecida com **18 tabelas**
- **Controle de versões e publicação:** GitHub e GitHub Actions

## Estrutura do banco — nomes das tabelas

| Grupo | Tabelas |
|---|---|
| Identidade | `usuarios`, `enderecos_usuario`, `preferencias_notificacao` |
| Ocorrências | `ocorrencias`, `tipos_ocorrencia`, `status_ocorrencia`, `historico_ocorrencia`, `atribuicoes_ocorrencia`, `fotos_ocorrencia`, `mensagens_chat`, `avaliacoes_atendimento` |
| Alertas e território | `alertas`, `alerta_bairros`, `alerta_notificacoes`, `bairros` |
| Administração | `relatorios`, `relatorio_modelos`, `configuracoes_sistema` |

O campo `perfil` faz parte de `usuarios`; não existe tabela separada denominada `perfil` na exportação analisada. A localização usa atributos de endereço e coordenadas, além da tabela `bairros`.

**Proteção de dados:** a estrutura integral do banco pode incluir detalhes sensíveis da aplicação e por isso não está disponível integralmente neste repositório público. Não são publicados registros, dados reais ou dumps do banco.

## Fontes de código
- [Frontend — repositório original](https://github.com/ptaissa-ai/simad-frontend-prod)
- [Arquitetura documentada](https://github.com/ptaissa-ai/simad-frontend-prod/blob/main/docs/arquitetura.md)
