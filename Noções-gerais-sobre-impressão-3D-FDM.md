# Noções gerais sobre impressão 3D FDM

## Introdução ao processo FDM

A impressão 3D FDM (Fused Deposition Modeling) é uma das técnicas mais comuns de manufatura aditiva. Nessa técnica, um filamento termoplástico é extrudido camada por camada para criar objetos tridimensionais. É amplamente utilizada devido à sua acessibilidade, facilidade de uso, e variedade de materiais disponíveis.

## Vantagens e Desvantagens

### Vantagens:
- **Custo-benefício:** Impressoras FDM tendem a ser mais baratas que outras tecnologias de impressão 3D.
- **Variedade de materiais:** Ampla gama de termoplásticos, como PLA, ABS, PETG, e outros.
- **Facilidade de uso:** Ideal para prototipagem rápida e pequenas produções.

### Desvantagens:
- **Resolução limitada:** Comparado a outras técnicas, a FDM pode apresentar uma resolução superficial inferior.
- **Força anisotrópica:** As peças impressas podem ser mais fracas nas direções entre as camadas.
- **Necessidade de suportes:** Objetos com overhangs exigem suportes que precisam ser removidos pós-impressão.

## Materiais Comuns Usados na Impressão FDM

Abaixo está uma tabela com as especificações dos materiais mais comuns utilizados na impressão 3D FDM, incluindo a temperatura que as peças feitas com cada material suportam:

| Material | Temperatura de Impressão | Temperatura da Mesa | Resistência Térmica (peça final) | Propriedades |
|----------|--------------------------|---------------------|----------------------------------|--------------|
| PLA      | 180°C - 220°C             | 20°C - 60°C          | Até 60°C                         | Biodegradável, fácil de imprimir, baixa resistência térmica |
| ABS      | 220°C - 250°C             | 80°C - 110°C         | Até 100°C                        | Resistente, durável, mas emite vapores, precisa de mesa aquecida |
| PETG     | 220°C - 250°C             | 60°C - 80°C          | Até 80°C                         | Combina facilidade de impressão com resistência, boa para peças funcionais |
| TPU      | 210°C - 230°C             | 30°C - 60°C          | Até 60°C                         | Flexível, resistente ao desgaste, bom para peças que exigem elasticidade |
| Nylon    | 240°C - 270°C             | 70°C - 100°C         | Até 120°C                        | Alta resistência mecânica, boa resistência térmica e química |
| PC       | 260°C - 310°C             | 80°C - 120°C         | Até 110°C                        | Muito resistente e durável, difícil de imprimir, excelente resistência térmica |

## Como Funciona uma Impressora FDM

Uma impressora FDM funciona pela extrusão de um filamento plástico através de um bico aquecido que deposita o material camada por camada sobre uma mesa de impressão. O modelo é construído a partir de baixo para cima, seguindo o design 3D previamente preparado no software de fatiamento.

### Infill e Suportes

- **Infill:** Refere-se à densidade interna do modelo impresso. Ele pode variar de 0% (ocoso) a 100% (sólido), influenciando a resistência e o tempo de impressão. A escolha do infill depende do uso da peça, onde densidades mais baixas são usadas para protótipos e densidades mais altas para peças funcionais.

- **Suportes:** Suportes são estruturas temporárias que sustentam partes do modelo durante a impressão. Eles são necessários para imprimir áreas suspensas (overhangs) e são removidos após a impressão. A configuração dos suportes pode ser ajustada para minimizar resíduos e facilitar a remoção.

---

Essa página fornece uma visão geral dos princípios fundamentais da impressão 3D FDM. Para mais detalhes sobre o processo de impressão no INEP, visite a página [Processo de impressão no INEP](./Processo-de-impressão-no-INEP).