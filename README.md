# 📦 Chamada de Peças

Demo de um sistema de **chamada ativa de peças**: o operador da linha toca na peça que está acabando e o almoxarifado recebe a chamada na hora, com cronômetro e alerta de SLA.

**[▶ Abrir demo online](https://matheusmlc06.github.io/chamada-pecas/)**

> Recriação de portfólio, feita do zero com dados fictícios. As versões que desenvolvi e mantive em produção (miudezas e armazém de peças) rodavam em **ColdFusion + Oracle**, em monitores na linha e no almoxarifado.

## Funcionalidades

- **Tela da linha**: escolhe o posto, a quantidade e toca na peça
- **Tela do almoxarifado**: fila em cartões com cronômetro, ordenada pela chamada mais antiga
- **SLA configurável**: o cartão fica amarelo perto do limite e pisca vermelho quando passa
- **Fluxo**: Aberta → Em separação → Entregue
- **Indicadores**: chamadas abertas, acima do SLA, atendidas no dia e tempo médio de atendimento
- **Histórico do dia** com horário da chamada, da entrega e tempo total

## Como rodar

Abra o index.html no navegador (ou use o link da demo). Os dados ficam no localStorage e reiniciam a cada dia.

## Tecnologias

HTML · CSS · JavaScript · localStorage
*(original: ColdFusion 2023 · Oracle)*

---
Feito por [Matheus Lima](https://github.com/MatheusMlc06)
