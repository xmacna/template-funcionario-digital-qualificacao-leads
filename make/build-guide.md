# Guia Make - qualificacao de leads com IA

Data: 2026-06-01

Este guia transforma a especificacao `lead-qualification.scenario-spec.json` em um cenario Make sem credenciais e sem dados reais.

## Estrutura recomendada

1. Entrada de lead
   - Use formulario, planilha, data store ou entrada manual.
   - Campos minimos: nome, empresa, segmento, canal, dor principal, volume mensal, urgencia e uso de CRM.

2. Normalizacao
   - Padronize `urgency` para `low`, `medium` ou `high`.
   - Converta `monthly_volume` para numero.
   - Converta `uses_crm` para booleano.

3. Score
   - Dor clara: +25.
   - Volume mensal >= 300: +25.
   - Volume mensal >= 100: +15.
   - Volume mensal >= 30: +8.
   - Urgencia alta: +25.
   - Urgencia media: +15.
   - Usa CRM: +15.
   - Limite o score entre 0 e 100.

4. Roteamento
   - `score >= 75`: `sales_meeting`.
   - `score >= 55`: `diagnostico`.
   - urgencia alta com dor clara: `human_handoff`.
   - demais casos: `nurture`.

5. Saida
   - Gere objeto compatvel com `schemas/lead-qualification-output.schema.json`.
   - Envie para planilha, CRM ou fila comercial apenas depois de configurar conexoes proprias.

## Campos de descricao publica

Titulo:

```text
Qualificacao de leads com IA para vendas B2B
```

Descricao curta:

```text
Automacao para pontuar leads por dor, volume, urgencia e uso de CRM, roteando para diagnostico, reuniao comercial, transferencia humana ou nutricao.
```

Informacoes adicionais:

```text
Este cenario e uma base segura para IA para vendas, SDR com IA e Funcionarios Digitais com IA. A versao publica nao contem credenciais, dados reais nem envio automatico. Configure sua propria origem de lead, conexoes e destino antes de usar em producao.
```
