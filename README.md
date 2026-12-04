# 📈 Sumário Executivo | Analytics Intraday & Consolidado Mensal

[![Excel](https://img.shields.io/badge/Excel-.XLSB-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](#)
[![VBA](https://img.shields.io/badge/VBA-Automated-blue?style=for-the-badge)](#)
[![SQL](https://img.shields.io/badge/SQL-Server-CC292B?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)](#)
[![Data Source](https://img.shields.io/badge/Insumos-NICE_CXone-00A4EF?style=for-the-badge)](#)
[![Granularidade](https://img.shields.io/badge/Visão-Intraday_&_Mensal-orange?style=for-the-badge)](#)

O **Sumário Executivo** é a evolução analítica do ecossistema de monitoramento operacional alimentado por insumos do **NICE CXone**. Além de preservar a visibilidade tática dos intervalos de 30 minutos, o projeto consolida o **resultado mensal (MTD)** e introduz cortes multidimensionais de tempo, permitindo diagnosticar desvios de planejamento, sazonalidades e tendências de performance em múltiplos horizontes.

---

## 🖼️ Visão Geral

![Capa do Sumário Executivo](assets/img/capa.png)

---

## 🧭 Dimensões Analíticas & Granularidade

A modelagem de dados foi estruturada para permitir navegação fluida entre o micro (janela intraday) e o macro (fechamento mensal):

| Dimensão | Granularidade | Objetivo Analítico |
| :--- | :--- | :--- |
| **Intervalo** | Janelas de 30 min | Identificar picos de tráfego intraday, gargalos de fila e aderência de escala. |
| **Dia** | Diária (MTD) | Acompanhar a evolução diária dos KPIs e o ritmo de atingimento das metas acumuladas no mês. |
| **Dia da Semana** | Seg a Sex | Mapear padrões recorrentes de comportamento operacional ao longo da semana útil. |
| **Turno** | Manhã, Tarde | Comparar eficiência operacional, curva de TMA e entrega de SLA entre diferentes faixas horárias. |
| **Semana** | 1ª a 5ª Semana | Avaliar a estabilidade operacional semana a semana e medir o impacto de planos de ação. |
| **Quinzena** | 1ª e 2ª Quinzena | Apoiar rituais gerenciais de fechamento parcial e recalibração de forecast. |

---

## 📊 Painéis Executivos & Dashboards

### 1. Dashboard OnePage (Consolidado Executivo)
Centralizador estratégico com visão macro integrada do acumulado mensal (MTD), projetado para leitura executiva imediata.

![Dashboard OnePage](assets/img/dash-onepage.png)

- **Pontos Altos:**
  - **KPIs de Alto Impacto:** 12 cartões consolidados cobrindo volumetria (*Planejadas, Oferecidas, Atendidas, Abandonadas*), tempos (*TMA/TME*), dimensionamento (*HC Planejado vs. Realizado*, *Taxa de Ocupação*), transferências e pausas.
  - **Gauge Dinâmico de SLA & Aderência Diária:** Medidor de Nível de Serviço (%NS) integrado ao histórico visual de *Dias Entregues vs. Não Entregues* ao longo do mês.

---

### 2. Painel de Filtros Multidimensionais
Gaveta interativa suspensa (`Selecione um Filtro`) sobreposta à área de visualização para cruzamento dinâmico de dados sem poluir o layout principal.

![Painel de Filtros](assets/img/dash-filtro.png)

- **Pontos Altos:**
  - **Segmentação Cruzada:** Permite combinar filtros de *Data, Quinzena, Semana, Dia da Semana, Intervalo* e *Turno* em um único painel retrátil.
  - **UX Limpa:** Maximiza a área útil dos gráficos mantendo o acesso rápido aos controles de fatiamento.

---

### 3. Volumetria Comparativa — Visão Diária
Ferramenta de análise cruzada para confrontar o comportamento diário de dois indicadores volumétricos ao longo do mês.

![Volumetria Comparativo Dia](assets/img/dash-volumetria-comparativo-dia.png)

- **Pontos Altos:**
  - **Seleção Bi-Paramétrica:** Slicers independentes (`Indicador 1 Base` vs. `Indicador 2 Comparação`) permitindo cruzar métricas como *Atendidas vs. Atendidas 20s* ou *Forecast vs. Oferecidas*.
  - **Cards de Contexto Fixos:** Mantém o Nível de Serviço, PCA e volumes totais visíveis no topo durante toda a exploração.

---

### 4. Volumetria Comparativa — Visão por Intervalo & Turno
Detalhamento intraday da curva de tráfego comparada entre dois indicadores operacionais.

![Volumetria Comparativo Intervalo](assets/img/dash-volumetria-comparativo-intervalo.png)

- **Pontos Altos:**
  - **Curva Intraday (08:00 às 18:00):** Identificação precisa das janelas de 30 minutos com maior volume e maior gap de atendimento dentro do SLA.
  - **Quebra por Turno:** Gráfico lateral consolidando o comparativo entre *Manhã* e *Tarde*.

---

### 5. Volumetria Comparativa — Visão Semanal & Quinzenal
Consolidação macro temporal para diagnóstico de sazonalidade e ritmo de entrega ao longo do mês.

![Volumetria Comparativo Semana](assets/img/dash-volumetria-comparativo-semana.png)

- **Pontos Altos:**
  - **Triangulação Temporal:** Exibe simultaneamente o desempenho agrupado por *Quinzena*, *Semana do Mês* (1ª a 5ª) e *Dia da Semana* (Seg a Sex).
  - **Diagnóstico de Tendência:** Facilita a identificação de semanas atípicas ou dias específicos da semana com queda de eficiência.

---

### 6. Volumetria Isolada — Visão Diária
Análise focada na representatividade diária de um único indicador selecionado frente ao acumulado mensal.

![Volumetria Isolado Dia](assets/img/dash-volumetria-isolado-dia.png)

- **Pontos Altos:**
  - **Segmentação de Demanda:** Separa automaticamente os dias de *Alta Demanda* vs. *Baixa Demanda*, destacando os dias de pico em laranja com seus respectivos pesos percentuais.
  - **Índice de Concentração:** Gauge radial indicando quanto do volume total do mês está concentrado nos dias de maior pico.

---

### 7. Volumetria Isolada — Visão por Intervalo
Mapeamento da curva de concentração horária de um indicador específico ao longo da grade de atendimento.

![Volumetria Isolado Intervalo](assets/img/dash-volumetria-isolado-intervalo.png)

- **Pontos Altos:**
  - **Identificação de Janelas Críticas:** Isola os intervalos de 30 minutos de maior tráfego e quantifica sua representatividade frente ao volume total do dia.
  - **Seletor Dinâmico:** Alternância rápida entre *Abandonadas, Atendidas, Atendidas 20s, Efetuadas, Forecast, Oferecidas* e *Transferidas*.

---

### 8. Volumetria Isolada — Visão Semanal & Quinzenal
Estudo de evolução histórica e participação relativa de um indicador nos cortes quinzenais, semanais e por dia útil.

![Volumetria Isolado Semana](assets/img/dash-volumetria-isolado-semana.png)

- **Pontos Altos:**
  - **Balanço Quinzenal:** Cartões superiores e gráfico de barras horizontais comparando o volume absoluto e a participação percentual entre *1ª Quinzena* e *2ª Quinzena*.
  - **Variação Período Anterior:** Indicadores de crescimento ou retração percentual (*WoW* e entre dias da semana) acima de cada coluna.

---

### 9. Nível de Serviço (SLA) — Visão Diária
Acompanhamento diário do cumprimento da meta de atendimento no prazo (`%Ns20`) ao longo de todo o mês.

![Nível de Serviço Dia](assets/img/dash-volumetria-ns-dia.png)

- **Pontos Altos:**
  - **Curva Realizado vs. Desvio Forecast:** Linha de tendência diária acompanhada de marcadores direcionais de desvio frente ao planejado.
  - **Farol de Dias Entregues:** Gráfico de colunas classificando visualmente os dias que bateram a meta de 80% (laranja) e os dias ofensores (cinza).

---

### 10. Nível de Serviço (SLA) — Visão por Intervalo
Auditoria intradia de entrega de SLA para identificação de horários com degradação no tempo de resposta.

![Nível de Serviço Intervalo](assets/img/dash-volumetria-ns-intervalo.png)

- **Pontos Altos:**
  - **Diagnóstico de Ruptura Horária:** Evidencia exatamente em quais faixas horárias o Nível de Serviço cai abaixo do patamar contratado (ex: fim de turno).
  - **Painel Lateral Fixo:** Mantém o gauge consolidado de `% Nível de Serviço`, `Ns Forecast` e `Desvio Ns` sempre visíveis como referência.

---

### 11. Nível de Serviço (SLA) — Visão Semanal & Dia da Semana
Visão gerencial consolidada para avaliar a estabilidade do SLA entre semanas e dias úteis.

![Nível de Serviço Semana](assets/img/dash-volumetria-ns-semana.png)

- **Pontos Altos:**
  - **Comparativo Semana vs. Dia Útil:** Divide a tela entre o desempenho das *1ª a 5ª Semanas* e o comportamento médio de *Segunda a Sexta*.
  - **Detecção de Gargalos Recorrentes:** Destaca imediatamente dias específicos da semana que sistematicamente pressionam o SLA para baixo.

---

### 12. TMA Desvio — Visão Diária
Auditoria diária do Tempo Médio de Atendimento Realizado contra a meta orçada (TMA Forecast).

![TMA Desvio Dia](assets/img/dash-tma-desvio-dia.png)

- **Pontos Altos:**
  - **Segregação de Desvios:** Calcula automaticamente a média e a contagem de dias válidos com *Desvios Acima* e *Desvios Abaixo* do parâmetro planejado.
  - **Visão Multinível:** Combina a série diária principal com consolidados inferiores por *Semana* e *Dia da Semana*.

---

### 13. TMA Desvio — Visão por Intervalo
Monitoramento intraday da variação do TMA em relação ao planejado por janela de 30 minutos.

![TMA Desvio Intervalo](assets/img/dash-tma-desvio-intervalo.png)

- **Pontos Altos:**
  - **Rastreio de Gargalos Horários:** Indicadores direcionais (setas verdes e vermelhas) apontando o desvio percentual exato em cada intervalo.
  - **Evolução de Turno:** Painel inferior dedicado a comparar o TME e a variação do TMA frente ao turno anterior.

---

### 14. TMA Picos — Visão Diária
Estudo de elasticidade entre o volume de demanda e o tempo médio de atendimento ao longo dos dias do mês.

![TMA Picos Dia](assets/img/dash-tma-picos-dia.png)

- **Pontos Altos:**
  - **Classificação por Intensidade de Demanda:** Destaca em laranja os dias de *Alta Demanda* e mede o impacto percentual direto no TMA consolidado por meio de gauges radiais.
  - **Correlação com TME:** Linha pontilhada inferior exibindo a curva diária de Tempo Médio de Espera para avaliar reflexos na fila.

---

### 15. TMA Picos — Visão por Intervalo
Análise de comportamento do TMA nos horários de pico da operação versus janelas de baixa demanda.

![TMA Picos Intervalo](assets/img/dash-tma-picos-intervalo.png)

- **Pontos Altos:**
  - **Identificação de Horários Críticos:** Isola os intervalos de maior pressão operacional e quantifica o quanto o TMA sobe nesses picos em relação à média do dia.
  - **Alerta de Represamento de Fila:** Evidencia visualmente o impacto de picos de TMA no crescimento do TME nos horários subsequentes.

---

### 16. TMA Picos — Visão Semanal & Quinzenal
Consolidado gerencial de picos e desvios de TMA agrupado por quinzenas, semanas e dias da semana.

![TMA Picos Semana](assets/img/dash-tma-picos-semana.png)

- **Pontos Altos:**
  - **Comparativo Quinzenal:** Cartões de destaque lateral confrontando TMA e TME realizados entre a *1ª Quinzena* e a *2ª Quinzena*.
  - **Sazonalidade de Tempos:** Cruzamento visual entre o desvio de TMA e a curva de TME por semana do mês e dia da semana.

---

## 🔍 Visões Analíticas & Tabelas Dinâmicas (Aba Sumário)

A camada analítica do relatório combina **Tabelas Dinâmicas manipuladas via VBA** com formatação condicional baseada nas metas do negócio (`%Abandonadas ≤ 2,00%`, `%Ns 20s ≥ 80,00%`, `TMA ≤ 700s`) e botões de navegação rápida para alternar entre agrupamentos temporais e blocos de indicadores (*Todos, Volumetria, Tempos, %Tempos*).

### 1. Analítico por Dia (Série Histórica MTD)
Detalhamento diário completo de todos os indicadores do mês com linha de consolidado fixada no topo e sinalizadores visuais de meta.

![Analítico Dia](assets/img/analitico-dia.png)

---

### 2. Analítico por Dia da Semana
Agrupamento por dia útil (`Seg` a `Sex`) para auditoria tabular de comportamento recorrente e identificação de dias ofensores de SLA e TMA.

![Analítico Dia da Semana](assets/img/analitico-dia-semana.png)

---

### 3. Analítico por Intervalo (Grade Intraday)
Visão tabular de todas as janelas de 30 minutos (`07:30` às `18:30`), permitindo cruzar volume oferecido, abandono e tempo de atendimento horário a horário.

![Analítico Intervalo](assets/img/analitico-intervalo.png)

---

### 4. Analítico por Quinzena (`Quinzena >> Data`)
Estrutura hierárquica expansível que consolida os totais da **1ª Quinzena** e **2ª Quinzena** mantendo o drill-down diário acessível na mesma matriz.

![Analítico Quinzena](assets/img/analitico-quinzena.png)

---

### 5. Analítico por Semana (`Semana >> Dia da Semana`)
Visão multinível agrupada da **1ª à 5ª Semana**, permitindo expandir qualquer semana para auditar o desempenho individual de cada dia útil.

![Analítico Semana](assets/img/analitico-semana.png)

---

### 6. Analítico por Turno (`Turno >> Intervalo`)
Consolidação tabular comparando os turnos **Manhã** e **Tarde**, com abertura hierárquica por intervalo de 30 minutos para diagnóstico de passagem de turno.

![Analítico Turno](assets/img/analitico-turno.png)

---

## 🎯 Indicadores Monitorados

| Indicador | Sigla | Descrição |
| :--- | :--- | :--- |
| **Forecast** | Previsão | Volume de chamadas/contatos projetado pelo planejamento para o período. |
| **Volumetria** | Realizado | Volume efetivamente recebido, atendido, transferido e abandonado. |
| **Tempos de Atendimento** | TMA / TME | Tempo Médio de Atendimento operacional e Tempo Médio de Espera em fila. |
| **Nível de Serviço** | NS (%) | Percentual de contatos atendidos dentro do tempo limite de SLA (20 segundos). |
| **Dimensionamento** | HC / Ocupação | Comparativo entre Headcount planejado vs. realizado e taxa de ocupação da equipe. |

---

## 📂 Arquitetura do Repositório

```text
sumario-executivo/
├── assets/
│   └── img/                                    # Capturas de tela dos 23 painéis e visões analíticas
│       ├── analitico-dia-semana.png
│       ├── analitico-dia.png
│       ├── analitico-intervalo.png
│       ├── analitico-quinzena.png
│       ├── analitico-semana.png
│       ├── analitico-turno.png
│       ├── capa.png
│       ├── dash-filtro.png
│       ├── dash-onepage.png
│       ├── dash-tma-desvio-dia.png
│       ├── dash-tma-desvio-intervalo.png
│       ├── dash-tma-picos-dia.png
│       ├── dash-tma-picos-intervalo.png
│       ├── dash-tma-picos-semana.png
│       ├── dash-volumetria-comparativo-dia.png
│       ├── dash-volumetria-comparativo-intervalo.png
│       ├── dash-volumetria-comparativo-semana.png
│       ├── dash-volumetria-isolado-dia.png
│       ├── dash-volumetria-isolado-intervalo.png
│       ├── dash-volumetria-isolado-semana.png
│       ├── dash-volumetria-ns-dia.png
│       ├── dash-volumetria-ns-intervalo.png
│       └── dash-volumetria-ns-semana.png
├── dist/                                       # Diretório local do executável (.xlsb ignorado no Git)
│   └── .gitkeep
├── docs/                                       # Dicionário de regras de negócio e documentação técnica
└── src/
    ├── sql/                                    # Queries e views de agregação intraday e histórica (MTD)
    └── vba/                                    # Código-fonte VBA extraído e modularizado
        ├── forms/                              # UserForms de interface e glossário (.frm, .frx)
        ├── modules/                            # Módulos de atualização, PivotTables e logs (.bas)
        └── objects/                            # Eventos de Worksheets e Workbook (.cls)