# 📈 Sumário Executivo | Analytics Intraday & Consolidado Mensal

[![Excel](https://img.shields.io/badge/Excel-.XLSB-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](#)
[![VBA](https://img.shields.io/badge/VBA-Automated-blue?style=for-the-badge)](#)
[![SQL](https://img.shields.io/badge/SQL-Server-CC292B?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)](#)
[![Granularidade](https://img.shields.io/badge/Visão-Intraday_&_Mensal-orange?style=for-the-badge)](#)

O **Sumário Executivo** é a evolução analítica do ecossistema de monitoramento operacional. Além de preservar a visibilidade tática dos intervalos do dia, o projeto consolida o **resultado mensal (MTD)** e introduz cortes multidimensionais de tempo, permitindo diagnosticar desvios de planejamento, sazonalidades e tendências de performance em múltiplos horizontes.

---

## 🖼️ Visão Geral

![Capa do Sumário Executivo](assets/img/capa.png)

---

## 🧭 Dimensões Analíticas & Granularidade

A modelagem de dados foi estruturada para permitir navegação fluida entre o micro (janela de 30 minutos) e o macro (fechamento mensal), respondendo a diferentes perguntas de negócio:

| Dimensão | Granularidade | Objetivo Analítico |
| :--- | :--- | :--- |
| **Intervalo** | Janelas de 30 min | Identificar picos de tráfego intraday, gargalos de fila e aderência de escala em tempo real. |
| **Dia** | Diária (D-1 / MTD) | Acompanhar a evolução diária dos KPIs e o ritmo de atingimento das metas acumuladas no mês. |
| **Dia da Semana** | Seg a Dom | Mapear padrões recorrentes de comportamento (ex: efeito segunda-feira ou queda de volume no fim de semana). |
| **Turno** | Manhã, Tarde, Noite | Comparar eficiência operacional, curva de TMA e entrega de SLA entre diferentes faixas horárias. |
| **Semana** | Semanal (WoW) | Avaliar a estabilidade operacional semana a semana e medir o impacto de planos de ação corretivos. |
| **Quinzena** | 1ª e 2ª Quinzena | Apoiar rituais gerenciais de fechamento parcial, faturamento e recalibração de forecast. |

---

## 📊 Painéis Executivos & Dashboards

### 1. Dashboard Executivo Mensal (Consolidado MTD)
Visão estratégica de alto nível reunindo o acumulado do mês contra o planejamento orçado.

![Dashboard Executivo Mensal](assets/img/dashboard-mensal.png)

- **Pontos Altos:**
  - **Cards de Performance Acumulada:** Consolidado mensal de volumetria (*Planejada, Oferecida, Atendida, Abandonada*), tempos médios (*TMA/TME*) e Nível de Serviço (*%NS*).
  - **Termômetro de Aderência:** Indicadores visuais de desvio percentual em relação ao forecast mensal para tomada de decisão gerencial.

---

### 2. Painel Multi-Dimensional (Análise Temporal Cruzada)
Tela interativa desenhada para fatiar os indicadores operacionais pelas seis dimensões temporais do projeto.

![Dashboard Dimensões](assets/img/dashboard-dimensoes.png)

- **Pontos Altos:**
  - **Slicers Dinâmicos:** Alternância instantânea entre *Intervalo, Dia, Dia da Semana, Turno, Semana* e *Quinzena* sem latência de recálculo.
  - **Comparativo de Sazonalidade:** Identificação imediata de quais turnos,