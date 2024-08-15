# Processo de impressão no INEP

## Leitura Obrigatória

Antes de tentar imprimir qualquer coisa, é **obrigatório** que você leia os outros pontos desta Wiki. Isso evitará erros e desperdícios desnecessários de material. A impressão 3D exige um conhecimento básico sobre os processos, materiais e configurações envolvidos, e seguir as orientações aqui descritas é essencial para garantir a qualidade e eficiência das suas impressões.

## Preparação dos Arquivos

O processo de impressão começa com a criação ou obtenção de um modelo 3D, que é geralmente exportado em formatos como **.STL** ou **.3MF**. No entanto, a impressora 3D não consegue imprimir diretamente esses arquivos. É necessário preparar o modelo definindo diversas especificações, como:

- **Infill:** A densidade interna do modelo.
- **Altura da camada:** A espessura de cada camada impressa.
- **Espessura da parede:** A espessura das paredes externas do modelo.

Essa preparação é feita usando um software conhecido como **slicer**. O slicer converte o modelo 3D em um arquivo de código G (**.gcode**), que é o formato compreensível pela impressora. Para mais detalhes sobre como configurar o slicer e realizar essa preparação, consulte a página [Software: Slicer](./Software-Slicer).

### Recomendações ao Enviar Apenas o Modelo 3D

Se você optar por enviar apenas o modelo 3D (em formatos como .STL ou .3MF), é recomendado que você inclua algumas especificações importantes, especialmente se a peça for sujeita a esforços mecânicos. Nesses casos, é crucial informar a necessidade de um infill mais alto e outras especificações relevantes para garantir que a peça atenda às suas expectativas.

## Limitações

É importante entender os limites da impressora e do material utilizado. Para informações sobre as limitações da impressora, consulte a página [Nosso Hardware](./Nosso-Hardware). Para compreender as limitações dos materiais utilizados, visite a página [Noções gerais sobre impressão 3D FDM](./Noções-gerais-sobre-impressão-3D-FDM).

## Passo a Passo para o Processo de Impressão

### 1. Gerar o Arquivo do Modelo 3D

- Crie ou obtenha o modelo 3D em um software de CAD.
- Exporte o modelo em um dos formatos comuns, como **.STL** ou **.3MF**. Desses, o **.STL** é o mais recomendado.
- Lembre-se de verificar a resolução do arquivo STL, pois a forma de ajustar a resolução varia de um software de CAD para outro.

### 2. Carregar o Arquivo 3D no Slicer

- Carregue o arquivo 3D no seu slicer de preferência ([Software: Slicer](./Software-Slicer)).
- Modifique os parâmetros conforme necessário, como infill, altura da camada e suportes ([link para Software: Slicer](./Software-Slicer)).
- Clique em "Slice Plate" para calcular o tempo de impressão e o consumo de material. Anote essas informações, pois você precisará delas mais tarde.
- SIGA À RISCA OS INFORMATIVOS DA PARTE DE [SOFTWARE: SLICER](./Software-Slicer).

### 3. Gerar o Arquivo .Gcode e Salvar o Projeto

- Gere o arquivo **.gcode**.
- Salve o projeto completo pela aba "File -> Save Project" no slicer.

### 4. Envio dos Arquivos para Impressão

- Envie os dois arquivos (**.gcode** + projeto do slicer) junto com o tempo de impressão e o consumo de material em gramas para o técnico Pacheco.
- Combine com o Pacheco o processo de impressão.

### 5. Caso Não Vá Gerar o .Gcode

- Informe os parâmetros que você acha necessário para o técnico Pacheco e envie o arquivo em **.3MF** ou **.STL** (o **.STL** é o recomendado).

## Considerações Finais

Lembre-se de que o processo de impressão 3D, mesmo em uma impressora rápida como a nossa, é demorado e sujeito a falhas. É importante ter paciência e tomar cuidado com geometrias propensas a falhas para evitar retrabalhos.

---

Seguindo estas etapas e recomendações, você estará bem preparado para realizar impressões de alta qualidade no INEP. Caso tenha dúvidas, não hesite em procurar o técnico Pacheco ou consultar outras seções desta Wiki.