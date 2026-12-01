# E03, E06 e E09 — Arquitetura e banco

## Tecnologias utilizadas
- **Frontend:** Vue 3, TypeScript, Vite, Pinia e Vue Router.
- **Mapa e gráficos:** Leaflet e Chart.js.
- **Backend:** Laravel/PHP.
- **Hospedagem:** HostGator.
- **Banco de dados:** MySQL/MariaDB.
- **Versionamento e publicação:** GitHub e GitHub Actions.

## Estrutura documentada do banco: 18 tabelas

| Área | Tabelas |
|---|---|
| Identidade | `usuarios`, `enderecos_usuario`, `preferencias_notificacao` |
| Ocorrências | `ocorrencias`, `tipos_ocorrencia`, `status_ocorrencia`, `historico_ocorrencia`, `atribuicoes_ocorrencia`, `fotos_ocorrencia`, `mensagens_chat`, `avaliacoes_atendimento` |
| Alertas e território | `alertas`, `alerta_bairros`, `alerta_notificacoes`, `bairros` |
| Administração | `relatorios`, `relatorio_modelos`, `configuracoes_sistema` |

**Distinção importante:** `perfil` é atributo de `usuarios` e não uma tabela separada no banco exportado. O diagrama descritivo não substitui a exportação original.

[Repositório do frontend](https://github.com/ptaissa-ai/simad-frontend-prod) · [Documentação da arquitetura](https://github.com/ptaissa-ai/simad-frontend-prod/blob/main/docs/arquitetura.md)

A exportação integral não foi publicada neste repositório público, para evitar exposição de detalhes de estrutura e informações operacionais.
