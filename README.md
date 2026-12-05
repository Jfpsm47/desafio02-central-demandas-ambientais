# Desafio 02 — Central de Demandas Ambientais com n8n

Sistema de 7 workflows no n8n 2.42.5 que recebe, classifica, responde, escalona e relata as demandas da Central da SEMA-MT (dados fictícios).

- Enunciado: `Desafio-02-Central-de-Demandas-Ambientais.docx`
- Plano de execução e divisão da dupla: [`PLANO.md`](PLANO.md)
- Guia passo a passo do Integrante B: [`GUIA-INTEGRANTE-B.md`](GUIA-INTEGRANTE-B.md)
- Dados de entrada, gabarito e scripts do curso: `exemplos/`

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `workflows/` | Os 7 workflows exportados (JSON, sem chaves) |
| `evidencias/` | Capturas de Executions, execução da recepção e tabela de falhas |
| `exemplos/dados/resultado_envio.json` | Saída do `enviar_demandas.py` |
| `relatorio-AAAA-MM-DD.md` | Relatório gerado pelo workflow 6 |
| `conversas.md` | Os 6 roteiros do assistente |
| `LEIA-ME.md` | Importação, decisões técnicas e as 5 perguntas |

O material das aulas (Aula13–aula16) fica fora do repositório (`.gitignore`). A chave do webhook (`DESAFIO02_CHAVE_WEBHOOK`) fica no `.env` da raiz do curso.
