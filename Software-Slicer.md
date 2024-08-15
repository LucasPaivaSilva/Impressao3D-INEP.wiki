# Software: Slicer

## OrcaSlicer

O software de fatiamento que utilizamos no laboratório é o **OrcaSlicer**. Este é um software open-source poderoso e fácil de usar, que permite preparar seus modelos 3D para impressão com precisão e eficiência.

### Download e Instalação

Você pode baixar o OrcaSlicer diretamente do GitHub clicando no botão abaixo:

[![Baixar OrcaSlicer](https://img.shields.io/badge/Baixar%20OrcaSlicer-GitHub-blue?style=for-the-badge&logo=github)](https://github.com/SoftFever/OrcaSlicer/releases)

**Nota:** Certifique-se de baixar a **versão estável mais recente** e evite as Nightly Builds, que são versões de desenvolvimento e podem conter bugs.

Após o download, siga os passos abaixo para instalar o OrcaSlicer:

1. **Baixe o arquivo de instalação**: Clique no link acima para ser redirecionado para a página de releases do OrcaSlicer no GitHub.
2. **Escolha a versão estável**: Selecione a versão estável mais recente e baixe o instalador correspondente ao seu sistema operacional (Windows, macOS, ou Linux).
3. **Execute o instalador**: Após o download, abra o arquivo e siga as instruções de instalação na tela.
4. **Conclua a instalação**: Após a instalação, o OrcaSlicer estará pronto para uso.

### Configurações Iniciais

Depois de instalar o OrcaSlicer, siga estas etapas para configurá-lo para sua impressora:

1. **Adicione a Impressora**: Na primeira vez que abrir o OrcaSlicer, você será solicitado a adicionar sua impressora. É obrigatório selecionar o perfil do modelo **Creality K1 Max** disponível no OrcaSlicer e garantir que o bico de **0.4mm** esteja selecionado.

2. **Configurações de Material**: Configure os perfis de material com base nas especificações mencionadas na seção [Noções gerais sobre impressão 3D FDM](./Noções-gerais-sobre-impressão-3D-FDM). **É fundamental entender o que cada configuração faz para otimizar o uso do material e garantir a qualidade da impressão.**

3. **Ajustes de Qualidade**: Ajuste parâmetros como a altura da camada, densidade do infill, e velocidade de impressão conforme necessário para o seu projeto. **Aprender o impacto de cada configuração é crucial para alcançar os melhores resultados possíveis.**

### Explicação das Configurações

Aqui estão 10 das principais configurações que você deve entender ao usar o OrcaSlicer:

1. **Altura de Camada:**
   - Define a espessura de cada camada de impressão.
   - **Impacto:** Camadas mais finas (menor altura) resultam em uma superfície mais suave e maior detalhamento, mas aumentam o tempo de impressão.

2. **Infill:**
   - Refere-se à densidade interna do modelo.
   - **Impacto:** Um infill mais alto aumenta a resistência da peça, mas também o tempo e o material necessários para imprimir.

3. **Espessura de Parede:**
   - Determina a espessura das paredes externas do modelo.
   - **Impacto:** Paredes mais grossas melhoram a resistência mecânica e a impermeabilidade, mas consomem mais material.

4. **Suportes:**
   - Estruturas temporárias que sustentam partes do modelo durante a impressão.
   - **Impacto:** Necessário para modelos com overhangs. A remoção de suportes após a impressão pode exigir acabamento adicional.

5. **Densidade de Suporte:**
   - Define quão densos serão os suportes gerados.
   - **Impacto:** Suportes mais densos fornecem melhor suporte para a peça, mas são mais difíceis de remover e aumentam o uso de material.

6. **Temperatura do Bico (Padronizada):**
   - A temperatura do bico de extrusão.
   - **Impacto:** Configurada de acordo com o material utilizado. Geralmente, não requer muitas alterações uma vez definida.

7. **Temperatura da Mesa (Padronizada):**
   - A temperatura da mesa de impressão.
   - **Impacto:** Configurada para melhorar a adesão da primeira camada, geralmente não é necessário alterá-la após a configuração inicial.

8. **Velocidade de Impressão (Padronizada):**
   - Controla a velocidade com que o bico de extrusão se move.
   - **Impacto:** Já configurada para um equilíbrio entre qualidade e tempo de impressão. Modificações são raramente necessárias.

9. **Retract (Retração) (Padronizada):**
   - Move o filamento para trás durante as transições de impressão para evitar o vazamento de material.
   - **Impacto:** Geralmente padronizado para evitar problemas como "blobs" e "strings" (respingos e fios), raramente precisa de ajustes.

10. **Número de Top Layers (Camadas Superiores):**
    - Define quantas camadas sólidas serão impressas na parte superior da peça.
    - **Impacto:** Mais camadas superiores melhoram a aparência e a resistência da superfície superior, especialmente em peças com baixo infill.

---

Compreender essas configurações e como elas afetam o processo de impressão é essencial para obter peças de alta qualidade. Continue explorando e ajustando esses parâmetros conforme necessário para dominar o uso do OrcaSlicer.