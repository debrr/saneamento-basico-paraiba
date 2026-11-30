# Saneamento Básico na Paraíba: Análise Geoespacial e Histórica (SNIS / IBGE)

Painel interativo desenvolvido em Power BI para monitorar a cobertura de abastecimento de água e esgotamento sanitário nos 223 municípios da Paraíba, comparando o desempenho estadual com a média nacional e evidenciando desigualdades territoriais.

<img width="1113" height="626" alt="ag" src="https://github.com/user-attachments/assets/40fc6746-637e-4ed4-8c87-441d4f8976a5" />

---

## Objetivo

Construir um diagnóstico territorial e histórico do saneamento básico na Paraíba que permita:

- Identificar áreas críticas e bolsões de vulnerabilidade por município e mesorregião;
- Comparar a cobertura ponderada pela população com a distribuição de municípios por faixa de atendimento;
- Acompanhar a evolução histórica por década para distinguir déficits pontuais de problemas crônicos;
- Apoiar a priorização de ações e políticas públicas com base em critérios geoespaciais.

A abordagem metodológica reflete a prática de inteligência territorial aplicada ao mapeamento de indicadores regionais para identificação de zonas prioritárias.

---

## Demonstração

*Alternância dinâmica entre os indicadores de Água e Esgoto via bookmarks, atualizando KPIs, mapa coroplético, textos analíticos e distribuição regional na mesma tela.*

https://github.com/user-attachments/assets/71734295-c71b-496d-8162-d41c0f7c7802


*Páginas analíticas com filtro por década, ranking de municípios mais vulneráveis e tooltips sob demanda com a evolução histórica de cada município.*

https://github.com/user-attachments/assets/9ea81b40-a71a-4762-abf9-3db4fb08c560

---

## Principais Achados

### 1. O saneamento avançou, mas perdeu fôlego
A Paraíba ainda está atrás da média nacional tanto em água quanto em esgoto, e o ritmo de expansão praticamente parou na última década.
* **Água:** após um salto expressivo até 2010, a cobertura estagnou em torno de 75% da população.
* **Esgoto:** é o maior gargalo do estado. Mais de **2,4 milhões de paraibanos** não têm acesso à coleta — um serviço que parou de crescer desde 2015 e está muito atrás da rede de água.

### 2. A média regional esconde realidades opostas
Olhar apenas para os números agregados de cada mesorregião mascara desigualdades profundas:
* **Mata Paraibana:** lidera os índices do estado puxada pela capital, mas cerca de um terço dos seus municípios ainda vive em situação crítica no abastecimento de água.
* **Borborema:** concentra o maior número de cidades com bons índices de esgoto, porém são municípios pequenos. As cidades mais populosas puxam a cobertura real da região para baixo.
* **Sertão:** por ser a região com mais municípios, reúne tanto casos de sucesso quanto graves déficits em água, além de apresentar o pior cenário de esgoto do estado.

### 3. A falta de dados também é um diagnóstico
Quase **65% dos municípios paraibanos não informam dados de esgoto** ao SNIS (e cerca de 10% não reportam dados de água). Entre os que registram informações de esgoto, mais da metade está em situação crítica. Na prática, esse "apagão" expõe fragilidade na gestão local e indica que o déficit real do estado tende a ser ainda maior do que o registrado.

### 4. Duas frentes claras para priorização
Cruzar a evolução histórica com a distribuição geográfica revela que o problema exige estratégias diferentes para dois perfis de município:
* **Alto impacto populacional:** cidades populosas próximas a grandes centros com coleta de esgoto quase inexistente (como *Santa Rita* e *Queimadas*). Investir aqui gera retorno imediato para milhares de pessoas.
* **Vulnerabilidade crônica:** municípios do interior que permanecem em situação crítica desde os anos 2000 (como *Barra de Santana* em água e *Conceição* em esgoto), exigindo ações estruturais de longo prazo.

---

## Recursos Técnicos do Projeto

- **Navegação e Interatividade:** menu lateral fixo (Resumo, Água, Esgoto e Sobre) e alternância entre indicadores na página de Resumo usando Bookmarks e seleção de visuais.
- **Visualização Geoespacial:** mapa coroplético municipal construído com shapefile oficial da Paraíba (UFPB) e classificação dinâmica por faixas de cobertura.
- **Tooltips Analíticos:** páginas de tooltip configuradas para exibir a série histórica e KPIs individuais ao passar o mouse sobre cada município no mapa.
- **Modelagem e DAX:** tabelas desconectadas para classificação dinâmica de municípios por faixa de cobertura, cálculo de diferença em pontos percentuais (p.p.) frente à média nacional e tratamento explícito de municípios sem reporte.

---

## Limitações Metodológicas

- **Ano de referência:** 2022 (última consolidação disponível na base utilizada).
- **Subnotificação no SNIS:** municípios classificados como "Sem dados" não possuem registro para o ano de referência. Como a cobertura estadual e regional é ponderada pela população total (IBGE), a ausência de reporte em 144 municípios no esgotamento sanitário impacta os percentuais agregados e limita a visibilidade completa do território.

---

## Fontes de Dados

- **Saneamento:** Sistema Nacional de Informações sobre Saneamento (SNIS)
- **População:** Instituto Brasileiro de Geografia e Estatística (IBGE)
- **Malha Geográfica:** Shapefile dos municípios da Paraíba (UFPB)
- **Divisão Regional:** Mesorregiões da Paraíba (IBGE / Wikipedia)
