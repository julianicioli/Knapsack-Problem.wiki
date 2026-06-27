[Link para o artigo](https://pesc.coppe.ufrj.br/uploadfile/publicacao/3234.pdf)

## Autores
- Amanda Matos Ferreira

## Análise
Nesse contexto, o problema pode ser entendido como uma mochila bidimensional: há uma área disponível onde itens de formatos irregulares devem ser inseridos, cada um com um determinado valor associado. O objetivo continua sendo maximizar o lucro total, mas com uma dificuldade adicional — alguns itens escolhidos inicialmente podem não ser utilizados depois, caso coincidam com regiões defeituosas da placa.

Para lidar com esse cenário, o artigo utiliza um modelo de programação estocástica de dois estágios. No primeiro estágio, decide-se quais itens serão selecionados, sem saber exatamente onde estão os defeitos. No segundo estágio, após a revelação dessas imperfeições, os itens são efetivamente posicionados, podendo ocorrer perdas caso alguns deles não possam ser aproveitados.

Essa abordagem permite considerar diferentes cenários possíveis de defeitos, cada um com uma certa probabilidade, tornando o modelo mais próximo da realidade. Como resultado, as decisões tomadas tendem a ser mais robustas, já que levam em conta a incerteza do ambiente.
