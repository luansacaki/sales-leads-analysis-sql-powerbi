Análise de Leads – Concessionária

Projeto desenvolvido com foco em SQL (PostgreSQL) e Power BI, com foco em análise exploratória de dados e geração de insights estratégicos para apoio à tomada de decisão. 
---

Objetivo do Projeto

Analisar o perfil demográfico, socioeconômico e comportamental dos leads de uma concessionária, respondendo às seguintes questões:

- Qual a distribuição por gênero?
- Qual a faixa etária predominante?
- Como está o perfil salarial?
- Qual o status profissional dos leads?
- Que tipo de veículos são mais visitados?
- Qual a idade média dos veículos visitados?
- Quais marcas/modelos recebem mais visitas?

---

Tecnologias Utilizadas

- PostgreSQL – Manipulação e modelagem analítica dos dados
- SQL – Transformações, agregações e criação de métricas
- Power BI – Construção de dashboards interativos
- GitHub – Versionamento e documentação do projeto

---

Análises Realizadas

Foram criadas views SQL para estruturar os dados analíticos:

- vw_genero_leads
- vw_professional_status
- vw_faixa_etaria
- vw_faixa_salarial
- vw_classificacao_veiculos
- vw_faixa_idade_veiculo
- vw_veiculos_visitados

As análises contemplam:

✔ Perfil demográfica  
✔ Perfil socioeconômico  
✔ Comportamento de navegação  
✔ Preferências por categoria, marca e modelo

---

Dashboards

Perfil dos Leads
Inclui análises de:

- Gênero
- Faixa etária
- Faixa salarial
- Status profissional

Interesse em Veículos
Inclui:

- Classificação (novo vs seminovo)
- Idade dos veículos
- Marcas e modelos mais visitados

---

Principais Insights

- A análise exploratória dos dados revelou padrões relevantes no perfil dos leads e no comportamento de navegação:
- Predominância do público feminino, indicando maior interesse ou engajamento desse segmento.
- Concentração na faixa etária de 20 a 40 anos, sugerindo que o público é majoritariamente adulto jovem em fase ativa de consumo.
- Maior incidência na faixa salarial entre R$ 5.000 e R$ 10.000, apontando para um perfil de renda média.
- Leads com vínculo CLT representam a maior parcela, indicando estabilidade profissional predominante entre os clientes.
- Veículos seminovos concentram a maior parte das visitas, sugerindo maior atratividade por opções com melhor custo-benefício.

---
Possíveis Direcionamentos Estratégicos

Exemplo:

- Direcionar campanhas de marketing para mulheres entre 20–40 anos.
- Priorizar anúncios de veículos seminovos.
- Desenvolver ofertas financeiras alinhadas ao perfil de renda média.
- Criar comunicações segmentadas para profissionais CLT.
- Desenvolver estratégias comerciais para aumentar a atratividade de veículos novos, que apresentam baixa representatividade.
- Focar estoque e campanhas nas marcas e modelos com maior volume de interesse.
- Criar plano de ação para veículos com baixa saída e alto tempo de permanência em estoque.

---

Aprendizados

Durante este projeto pratiquei:

- Criação e organização de views no PostgreSQL
- Uso de CASE WHEN para categorização de dados
- Cálculo de percentuais e métricas analíticas
- Aplicação de CTEs (WITH)
- Estruturação de dados para consumo em BI
- Construção de dashboards analíticos no Power BI

-------------------------------------------------------------------------------------------------------------------------------------------------------------

Lead Analysis – Car Dealership

Project developed using SQL (PostgreSQL) and Power BI, focused on exploratory data analysis and generation of strategic insights to support decision-making.

---

Project Objective

- Analyze the demographic, socioeconomic, and behavioral profile of dealership leads, answering questions such as:
- What is the gender distribution?
- What is the predominant age group?
- How is income distributed?
- What is the most common professional status?
- Which types of vehicles receive the most visits?
- What is the average age of visited vehicles?
- Which brands and models concentrate the highest number of visits?

---

Technologies Used

- PostgreSQL – Data manipulation and analytical modeling
- SQL – Data transformation, aggregation, and metric creation
- Power BI – Interactive dashboard development
- GitHub – Version control and project documentation

---

Analytical Modeling

SQL views were created to structure the analysis:

- vw_genero_leads
- vw_professional_status
- vw_faixa_etaria
- vw_faixa_salarial
- vw_classificacao_veiculos
- vw_faixa_idade_veiculo
- vw_veiculos_visitados

---

The analyses cover:

✔ Demographic profile
✔ Socioeconomic profile
✔ Browsing behavior
✔ Category, brand, and model preferences

---

Dashboards
Lead Profile

Includes analysis of:

- Gender
- Age group
- Income range
- Professional status
- Vehicle Interest

Includes:

- Classification (new vs. used)
- Vehicle age
- Most visited brands and models

---

📈 Key Insights

The exploratory analysis revealed relevant patterns in lead profile and behavior:

- Female audience represents the majority of leads.
- Strong concentration in the 20–40 age range.
- Income mostly concentrated between R$ 5,000 and R$ 10,000.
- CLT (formally employed) professionals represent the largest share.
- Used vehicles receive the highest number of visits.

These findings indicate a young adult audience with medium income and professional stability, showing preference for vehicles with stronger cost-benefit appeal.

---

Strategic Recommendations

Based on the analysis, the following actions are suggested:

- Target marketing campaigns toward women aged 20–40.
- Prioritize promotion of used vehicles.
- Develop financing options aligned with middle-income customers.
- Create segmented communication strategies for formally employed professionals.
- Develop commercial strategies to increase attractiveness of new vehicles with low representation.
- Focus inventory and marketing efforts on high-interest brands and models.
- Implement action plans for slow-moving inventory.

---

Autor

Luan S.

---

Sobre o Projeto

Este projeto faz parte dos meus estudos em *Análise de Dados / BI*.
Feedbacks são bem-vindos!
