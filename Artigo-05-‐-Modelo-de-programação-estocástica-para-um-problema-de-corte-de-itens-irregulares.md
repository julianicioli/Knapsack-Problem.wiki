[Link para o artigo](https://repositorio.usp.br/bitstreams/d183902f-0e74-4565-8ddc-b6a470c74f80)

## Autores
- Layane Rodrigues de Souza Queiroz
- Marina Andretta

## Análise
O artigo propõe um modelo para resolver o problema de corte de itens irregulares considerando incerteza na demanda futura, algo comum em indústrias como têxtil e metalúrgica. O desafio é decidir quanto material preparar inicialmente, sabendo que produzir depois custa mais caro.

Para isso, é utilizado um modelo de programação estocástica de dois estágios. No primeiro estágio, define-se a quantidade inicial de material com base na demanda conhecida e em previsões. No segundo, após a demanda real ser revelada, são feitos ajustes, podendo exigir mais material a um custo maior. O modelo considera diferentes cenários futuros, cada um com uma probabilidade.

Como os itens têm formatos irregulares, o modelo usa técnicas específicas (no-fit raster e inner-fit raster) para garantir que as peças não se sobreponham e caibam corretamente na área disponível.

Os resultados mostram que considerar a incerteza gera soluções melhores e mais econômicas do que modelos que ignoram esse fator. Métricas como EVPI e VSS confirmam que a aleatoriedade impacta significativamente o problema. Por outro lado, o modelo exige alto custo computacional, já que o problema é complexo (NP-difícil).
