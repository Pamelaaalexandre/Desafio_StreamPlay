#  Streaming Engagement Analytics

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg) ![Pandas](https://img.shields.io/badge/Pandas-2.0+-green.svg) ![Matplotlib](https://img.shields.io/badge/Matplotlib-3.5+-orange.svg) ![License](https://img.shields.io/badge/License-MIT-yellow.svg)

Repositório contendo o pipeline de análise exploratória e tratamento de dados focado no comportamento de consumo de usuários em uma plataforma de streaming de vídeo.

##  Sobre o Projeto

Este projeto realiza a integração e análise multidimensional de duas fontes de dados distintas (catálogo de filmes e registros de sessões de visualizações) para extrair insights estratégicos sobre o tempo de tela, taxas de conclusão de vídeos e preferências de dispositivos por gênero cinematográfico.

##  Arquitetura dos Dados

O projeto processa dois conjuntos de dados principais:
* **`filmes.csv`**: Metadados das obras (ID, Título, Gênero, Ano de Lançamento, Duração e Classificação Indicativa).
* **`visualizacoes.csv`**: Logs das sessões dos usuários (ID da visualização, ID do usuário, carimbo de data/hora de início, tempo assistido em minutos, dispositivo utilizado e status de conclusão).

## e Principais Funcionalidades do Pipeline

1. **Integração de Dados (`Merge`)**: Associação completa entre o catálogo de mídias e as sessões de streaming.
2. **Tratamento Temporal**: Conversão de strings para objetos `datetime` e validação de consistência lógica (ex: garantir que o filme não foi assistido antes de seu próprio ano de lançamento).
3. **Métricas de Engajamento**: Cálculo dinâmico do percentual de progresso assistido por sessão de reprodução.
4. **Agrupamentos Multidimensionais**: Cruzamento avançado utilizando Pandas para avaliar a aderência de formatos por tipo de dispositivo e categoria.

##  Instalação e Requisitos

Para executar as análises localmente ou no Google Colab, você precisará instalar as dependências necessárias listadas em `requirements.txt` (ou rodar os seguintes comandos):

```bash
pip install pandas numpy matplotlib seaborn
```

##  Como Usar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/streaming-engagement-analytics.git
   ```
2. Certifique-se de que os arquivos `filmes.csv` e `visualizacoes.csv` estejam no mesmo diretório de execução.
3. Execute o notebook Jupyter ou script principal para gerar as estatísticas e os relatórios agregados.

##  Licença

Distribuído sob a licença MIT. Veja `LICENSE` para mais informações.

