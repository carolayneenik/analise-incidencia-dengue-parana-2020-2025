# Análise da Incidência de Dengue no Estado do Paraná (2020–2025)

**Dashboard no Looker Studio:** [https://datastudio.google.com/reporting/936ef35a-e845-4f24-881a-eeec7342a06f)

---

## 1. Contextualização do Problema
A dengue é uma arbovirose transmitida principalmente pela fêmea do mosquito *Aedes aegypti*, representando um desafio recorrente para a saúde pública do Paraná. 
A ausência de uma visão integrada entre volume absoluto de casos e taxas proporcionais à população dificulta o planejamento preventivo e a alocação eficiente de recursos 
hospitalares e de vigilância vetorial.

Este projeto responde à seguinte problemática: **como os casos de dengue se comportaram nos 399 municípios paranaenses entre 2020 e 2025?
quais regiões concentram maior risco? quais padrões orientam ações preventivas?**

---

## 2. Coleta de Dados
Foram utilizadas fontes públicas, oficiais:
* **Portal de Dados Abertos do SUS / SINAN (Ministério da Saúde):** 
* **IBGE (Instituto Brasileiro de Geografia e Estatística):** 
* **Secretaria de Estado da Saúde do Paraná (SESA-PR):** 

---

## 3. Modelagem, Limpeza e Análise Exploratória
Os dados brutos foram consolidados, auditados e estruturados na planilha [`Dengue_PR_2020_2025_2.xlsx`](dados/Dengue_PR_2020_2025_2.xlsx), seguindo as etapas:
1. **Padronização Geográfica e Temporal:** Cruzamento das bases de notificações com as estimativas populacionais via **Código IBGE (6 dígitos)** para todos os **399 municípios** ao longo dos **6 anos** (`2.394` registros totais).
2. **Auditoria de Integridade (`Controle_Consolidacao`):** Verificação automatizada garantindo `0` duplicidades, `0` campos vazios e `0` inconsistências lógicas (casos confirmados maiores que notificações).
3. **Engenharia de Indicadores:**
   * **Incidência por 100 mil habitantes:** `(Casos Classificados / População de Referência) × 100.000`
   * **Taxa de Confirmação (%):** `(Casos Classificados / Total de Notificações) × 100`
   * **Variação Anual (%):** Evolução percentual ano a ano de casos e incidência estadual.

---

## 4. Visualização dos Resultados (Looker Studio)
O dashboard foi estruturado em três páginas interativas com filtro dinâmico por período:

### Visão Geral e Ciclicidade Epidêmica
![Visão Geral](imagens/Visão_geral.jpeg)

### Distribuição Geográfica no Paraná
![Mapa Geográfico](imagens/Mapa_geografico.jpeg)

### Rankings: Volume Absoluto vs. Incidência Relativa
![Ranking](imagens/Ranking.jpeg)

---

## 5. Conclusões e Recomendações
* **Endemia Generalizada:** Dos 399 municípios do Paraná, **264 (66,2%)** registraram casos confirmados em todos os 6 anos analisados, e apenas 1 município
* (*Agudos do Sul*) não apresentou registros no período. Em 2024, **354 municípios (88,7%)** ultrapassaram o limiar epidêmico de 300 casos/100 mil hab.
* **Paradoxo Volume vs. Risco Relativo:** Polos urbanos concentram a maior carga absoluta (Londrina, Foz do Iguaçu, Cascavel, Maringá e Cambé
* somam **332.215 casos**, ou **25,6%** do estado), enquanto municípios de pequeno porte sofrem maior pressão proporcional
* (como *Iguatu*, com **37.465 casos/100 mil hab.** em 2024, e *Iracema do Oeste*, com média anual de **8.104/100 mil hab.**).
* **Ciclicidade e Retração em 2025:** Após o pico histórico de **624.200 casos** em 2024 (`5.278,8` por 100 mil hab.), o estado registrou retração
* de **-85,2%** em 2025 (`93.081` casos), padrão semelhante à queda de **-88,5%** ocorrida em 2021 após a onda de 2020.

### Sugestões de Ações
1. **Alocação Assistencial por Volume:** Dimensionar leitos de hidratação, UPAs e insumos laboratoriais nos grandes polos regionais
2.  (Ranking 10 em casos absolutos).
3. **Força-Tarefa Preventiva por Incidência:** Priorizar equipes de apoio estadual, bloqueio vetorial e mutirões nos municípios pequenos
4.  de alta incidência recorrente antes do verão.
5. **Vigilância Contínua em Anos Interepidêmicos:** Manter a cobertura de visitas dos Agentes de Combate às Endemias (ACE) nos períodos
6.  de queda (como 2025) para evitar novos rebotes epidêmicos.
