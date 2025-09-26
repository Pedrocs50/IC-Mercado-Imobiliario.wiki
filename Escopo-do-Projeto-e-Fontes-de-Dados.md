# Escopo do Projeto e Fontes de Dados

_Última atualização: 26 de Setembro de 2025_

## 1. Resumo e Pergunta de Pesquisa

O objetivo central deste projeto é desenvolver e avaliar modelos preditivos para o mercado imobiliário residencial da cidade de Jacareí-SP. A pesquisa busca responder à seguinte pergunta:

> "É possível prever a tendência de preços de imóveis em Jacareí com um grau aceitável de precisão, utilizando uma combinação de dados públicos de anúncios e variáveis macroeconômicas?"

Este documento serve como a fonte de verdade para delimitar as fronteiras da análise, detalhar as variáveis de estudo e documentar as fontes de dados utilizadas.

---

## 2. Escopo Geográfico

* **Objeto de Estudo Principal:** O mercado imobiliário urbano do município de **Jacareí, São Paulo, Brasil**.

* **Justificativa da Escolha:**
    * Proximidade e familiaridade do pesquisador com a localidade.
    * Mercado imobiliário ativo e representativo de uma cidade de médio porte no Vale do Paraíba.
    * Disponibilidade de dados públicos e de portais de anúncios com volume considerável para a região.

* **Nível de Granularidade:**
    * **Alvo Primário:** Análise a nível de **bairro**. A viabilidade dependerá da qualidade e volume dos dados coletados.
    * **Alvo Secundário (Fallback):** Caso a análise por bairro se mostre inviável, o escopo será consolidado para uma análise a nível de **município**.

---

## 3. Escopo Temporal

* **Período de Análise Histórica:** 01 de Janeiro de 2020 a 31 de Agosto de 2025.

* **Justificativa da Escolha:**
    * O período engloba as dinâmicas de mercado pré, durante e pós-pico da pandemia de COVID-19.
    * Coincide com a disponibilidade de dados históricos consistentes das fontes de dados macroeconômicos.

* **Frequência de Agregação:** Os dados de anúncios serão coletados continuamente, mas serão agregados em uma frequência **mensal** para a criação das séries temporais.

---

## 4. Fontes de Dados e Variáveis de Estudo

### 4.1. Dados Imobiliários (Variável Dependente Principal)

* **Fonte:** Web scraping de portais imobiliários públicos.
* **Portais Alvo:**
    * Zap Imóveis
    * Viva Real
* **Variáveis a Serem Coletadas:**
    * `preco_anuncio` (Numérico): Valor de venda do imóvel em Reais (R$).
    * `area_m2` (Numérico): Área útil do imóvel em metros quadrados.
    * `bairro` (Categórico): Bairro de localização do imóvel.
    * `quartos` (Numérico): Quantidade de dormitórios.
    * `banheiros` (Numérico): Quantidade de banheiros.
    * `vagas_garagem` (Numérico): Quantidade de vagas de garagem.
    * `tipo_imovel` (Categórico): Ex: "Casa", "Apartamento".

### 4.2. Dados Macroeconômicos (Variáveis Independentes/Explicativas)

* **Fonte:** APIs públicas do Banco Central (SGS) e IBGE (SIDRA).

| Variável                 | Fonte         | Código da Série (se aplicável) | Frequência | Justificativa de Inclusão                                         |
| :----------------------- | :------------ | :----------------------------- | :--------- | :---------------------------------------------------------------- |
| **Taxa SELIC (Meta)** | Banco Central | 432                            | Mensal     | Principal taxa de juros, influencia o custo do crédito imobiliário. |
| **IPCA (Inflação)** | Banco Central | 433                            | Mensal     | Mede a inflação, impactando o poder de compra e o valor real.     |
| **CUB/m² - SP** | IBGE / SindusCon | A ser pesquisado               | Mensal     | Custo Unitário Básico da Construção, proxy para custos do setor.  |
| **Taxa de Desemprego** | IBGE (PNAD)   | A ser pesquisado               | Trimestral | Influencia a capacidade de compra e a confiança do consumidor.    |

---

## 5. Fora do Escopo

Para manter o foco e a viabilidade do projeto, os seguintes itens **não** serão analisados:

* Mercado de **aluguéis**. O foco é exclusivamente no mercado de **venda**.
* Imóveis **rurais, comerciais ou industriais**.
* Análise de fatores micro-locacionais (ex: insolação do imóvel, qualidade da rua, etc.).
* Modelagem do tempo de venda de um imóvel (liquidez).