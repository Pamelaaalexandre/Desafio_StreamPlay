# # Análise de Consumo e Engajamento de Filmes (Streaming)

Este repositório contém um pipeline de análise exploratória de dados focado no comportamento de consumo de usuários em uma plataforma de streaming de vídeo. O projeto integra metadados de catálogo com registros detalhados de sessões de visualização.

##  Estrutura dos Dados

A análise baseia-se em dois conjuntos de dados principais carregados de arquivos CSV:

1. **Catálogo de Filmes (`filmes.csv`)**:
   - `filme_id`: Identificador único do filme (Chave Primária).
   - `titulo`: Título da obra.
   - `genero`: Gênero cinematográfico (Animação, Ação, Comédia, Documentário, Drama, Ficção Científica, Romance, Terror).
   - `ano_lancamento`: Ano de estreia do filme.
   - `duracao_min`: Tempo total de duração do filme em minutos.
   - `classificacao_indicativa`: Faixa etária recomendada.
   - `diretor_ficticio`: Nome do diretor associado.

2. **Histórico de Visualizações (`visualizacoes.csv`)**:
   - `visualizacao_id`: Identificador único da sessão.
   - `filme_id`: Identificador do filme assistido (Chave Estrangeira).
   - `usuario_id`: Código de identificação do usuário.
   - `data_hora_inicio`: Timestamp de início da reprodução.
   - `tempo_assistido_min`: Minutos efetivamente assistidos pelo usuário.
   - `dispositivo`: Aparelho utilizado (Celular, Computador, Console, Smart TV, Tablet).
   - `concluido`: Booleano indicando se o usuário assistiu ao filme até o fim.

---

##  Pipeline de Desenvolvimento e Análises

### 1. Carga e Diagnóstico de Dados
Leitura rápida dos dados utilizando Pandas para compreender os tipos de variáveis, contagem de registros não nulos e ocupação de memória física.

### 2. Integração e Limpeza (Merge & Datetime)
- Unificação das bases de dados por meio de um `inner join` usando o campo chave `filme_id`.
- Conversão do campo `data_hora_inicio` para o tipo `datetime` nativo.
- Extração do ano da visualização para validação de integridade temporal (garantindo que o ano de visualização seja sempre maior ou igual ao ano de lançamento).

### 3. Estatísticas Descritivas e Métricas de Engajamento
- Levantamento de média, mediana, desvio padrão e limites (mínimo e máximo) para as variáveis de tempo de tela.
- Criação da métrica customizada **Percentual Assistido (`pct_assistido`)**: 
  $$\text{pct\_assistido} = \left( \frac{\text{tempo\_assistido\_min}}{\text{duracao\_min}} \right) \times 100$$
- Análise da frequência de visualização por título para identificar a cauda longa de popularidade do catálogo.

### 4. Visão Multidimensional (Dispositivo x Gênero)
Agrupamento avançado comparando a performance de retenção (`pct_assistido`) e taxas de conclusão (`concluido`) cruzando o dispositivo de acesso e os gêneros das produções.

---

## f Tecnologias Utilizadas

- **Python 3**
- **Pandas**: Manipulação de dados estruturados e agregação.
- **NumPy**: Suporte a operações matemáticas vetoriais.
- **Matplotlib & Seaborn**: Geração de visualizações e análise gráfica.

---
