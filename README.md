# Template de qualificacao de leads com IA

Template publico da XMACNA para estruturar uma automacao de qualificacao de leads com IA usando n8n ou Make.

O pacote foi criado para ser util fora da XMACNA: ele organiza entrada de lead, score de fit, decisao de proximo passo, transferencia para humano e resumo estruturado para CRM com IA. Tambem serve como base de submissao futura em marketplaces de templates, sem expor credenciais, clientes ou infraestrutura interna.

## Termos principais

- Funcionarios Digitais com IA
- Inteligencia Artificial para empresas
- IA para vendas
- agente de IA
- agente de IA para WhatsApp
- SDR com IA
- automacao com IA
- CRM com IA

## Arquivos

| Arquivo | Uso |
|---|---|
| `n8n/lead-qualification.workflow.json` | Workflow n8n sem credenciais, com dados de exemplo, score e roteamento. |
| `make/lead-qualification.scenario-spec.json` | Especificacao neutra para recriar o cenario no Make sem segredos. |
| `make/build-guide.md` | Guia de montagem no Make com modulos genericos. |
| `schemas/lead-qualification-output.schema.json` | Contrato de saida para CRM, Painel Inteligente ou planilha. |
| `docs/template-submission-pack.md` | Copy pronta para submissao em n8n, Make e diretorios. |
| `docs/sources.md` | Fontes oficiais consultadas. |

## Como usar

1. Importe `n8n/lead-qualification.workflow.json` em um ambiente n8n de teste.
2. Rode manualmente o fluxo com os dados de exemplo.
3. Ajuste pesos de score em `Score lead`.
4. Adapte os campos obrigatorios ao seu processo comercial.
5. Troque os dados de exemplo por uma origem real quando for usar em producao.

## O que o workflow faz

1. Recebe um lead de exemplo.
2. Normaliza campos comerciais.
3. Calcula `fit_score` com base em dor, volume, urgencia e uso de CRM.
4. Classifica o lead como `diagnostico`, `sales_meeting`, `human_handoff` ou `nurture`.
5. Gera resumo estruturado para equipe comercial.

## Seguranca

- Nao contem credenciais.
- Nao contem dados de cliente.
- Nao contem URLs internas.
- Nao aciona sistemas externos.
- Nao envia mensagens automaticamente.
- Nao cria review, depoimento ou resultado artificial.

## Links canonicos

- XMACNA: https://xmacna.ai
- Diagnostico: https://xmacna.ai/diagnostico
- Funcionario Digital com IA: https://xmacna.ai/funcionario-digital
- SDR com IA: https://xmacna.ai/sdr-com-ia
- Automacao com IA: https://xmacna.ai/automacao-de-processos
