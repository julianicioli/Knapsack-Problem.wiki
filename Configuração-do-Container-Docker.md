<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação Docker — Knapsack Project</h1>
<h2>Visão Geral</h2>
<p>O projeto utiliza Docker para isolar e executar o algoritmo de knapsack em um ambiente controlado, garantindo que todas as dependências estejam disponíveis independentemente da máquina do desenvolvedor.</p>
<hr>
<h2>Estrutura de Arquivos Relevantes</h2>
<pre><code>projeto/
├── models/
│   └── mochila_model.py       # Algoritmo do knapsack
├── metrics/
│   ├── main.py                # Ponto de entrada da execução
│   ├── metrics.py             # Cálculo de métricas
│   ├── graph_generator.py     # Geração de gráficos
│   └── output/                # Arquivos gerados pela execução
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
</code></pre>
<hr>
<h2>Dockerfile</h2>
<p>Define a imagem base e prepara o ambiente de execução.</p>
<pre><code class="language-dockerfile">FROM python:3.x
WORKDIR /metrics
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
</code></pre>
<ul>
<li>Usa uma imagem oficial do Python</li>
<li>Define <code>/metrics</code> como diretório de trabalho dentro do container</li>
<li>Instala as dependências listadas no <code>requirements.txt</code></li>
<li>Copia o código do projeto para dentro do container</li>
</ul>
<hr>
<h2>docker-compose.yml</h2>
<p>Orquestra a execução do container com as configurações de volumes e ambiente.</p>
<pre><code class="language-yaml">version: '3.8'

services:
  app:
    build: .
    container_name: knapsack_app
    ports:
      - "8000:8000"
    volumes:
      - ./metrics:/metrics
      - ./models:/models
    working_dir: /metrics
    environment:
      - PYTHONUNBUFFERED=1
</code></pre>
<ul>
<li><code>./metrics:/metrics</code> — monta a pasta local <code>metrics/</code> dentro do container, permitindo que alterações no código reflitam sem rebuild</li>
<li><code>./models:/models</code> — monta a pasta <code>models/</code> na raiz do container, tornando o algoritmo do knapsack acessível ao <code>main.py</code></li>
<li><code>PYTHONUNBUFFERED=1</code> — garante que os prints aparecem em tempo real no terminal</li>
<li><code>working_dir: /metrics</code> — define o diretório padrão de execução dentro do container</li>
</ul>
<hr>
<h2>requirements.txt</h2>
<p>Pacotes Python instalados automaticamente no container durante o build.</p>
<pre><code>pandas
matplotlib
psutil
</code></pre>
<ul>
<li><code>pandas</code> — manipulação e exportação dos resultados em CSV/JSON</li>
<li><code>matplotlib</code> — geração dos gráficos de desempenho</li>
<li><code>psutil</code> — coleta de métricas de uso de memória em tempo de execução</li>
</ul>
<hr>
<h2>main.py — Ponto de Entrada</h2>
<p>Importa o algoritmo do knapsack e coordena toda a execução.</p>
<pre><code class="language-python">import sys
sys.path.append("/")  # permite importar /models/mochila_model.py

from models.mochila_model import MochilaModel
from metrics import executar_medicao
from graph_generator import gerar_graficos
</code></pre>
<p>O <code>sys.path.append("/")</code> é necessário porque <code>models/</code> fica fora da pasta <code>metrics/</code> (diretório de trabalho), mas é montado na raiz <code>/</code> do container via volume.</p>
<p>Fluxo de execução:</p>
<ol>
<li>Define os casos de teste com capacidade e lista de itens</li>
<li>Para cada caso, chama <code>executar_medicao()</code> e coleta os resultados</li>
<li>Exporta os resultados para <code>output/metrics.csv</code> e <code>output/metrics.json</code></li>
<li>Chama <code>gerar_graficos()</code> para produzir os gráficos</li>
<li>Imprime um resumo no terminal</li>
</ol>
<hr>
<h2>metrics.py — Cálculo de Métricas</h2>
<p>Executa o algoritmo e mede seu desempenho em cada caso de teste.</p>
<p>Para cada execução são coletadas:</p>

Métrica | Descrição
-- | --
capacidade | Capacidade máxima da mochila no caso de teste
num_itens_disponiveis | Total de itens disponíveis para seleção
num_itens_selecionados | Quantidade de itens escolhidos pelo algoritmo
peso_total_usado | Soma dos pesos dos itens selecionados
valor_total | Soma dos valores dos itens selecionados
eficiencia | Razão entre valor total e peso total usado (valor / peso)
tempo_ms | Tempo de execução do algoritmo em milissegundos
memoria_mb | Variação de uso de memória RAM durante a execução (em MB)


<hr>
<h2>graph_generator.py — Gráficos Gerados</h2>
<p>Gera dois gráficos salvos em <code>output/</code>:</p>
<h3>Tempo de Execução x Itens</h3>
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/2a54073d-45e1-4165-8c47-8a911f64bde4" />


<p>Mostra como o tempo de execução varia conforme o número de itens disponíveis. Permite avaliar o comportamento de escalabilidade do algoritmo.</p>
<h3>Eficiência x Capacidade da Mochila</h3>
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/99e66bff-a3dc-4826-874e-38343ccb39ae" />

<p>Mostra a eficiência (<code>valor obtido / peso usado</code>) em função da capacidade da mochila. Permite avaliar quão bem o algoritmo aproveita o espaço disponível em diferentes cenários.</p>
<hr>
<h2>Como Executar</h2>
<p><strong>Subir o container:</strong></p>
Executar o script <code class="language-bash">./scripts/start.bat</code></pre>
<p><strong>Arquivos gerados em <code>metrics/output/</code>:</strong></p>
<ul>
<li><code>metrics.csv</code> — resultados detalhados de cada caso de teste</li>
<li><code>metrics.json</code> — resumo agregado das métricas</li>
<li><code>tempo_x_itens.png</code> — gráfico de tempo x número de itens</li>
<li><code>eficiencia_x_capacidade.png</code> — gráfico de eficiência x capacidade</li>
</ul></body></html><!--EndFragment-->
</body>
</html>