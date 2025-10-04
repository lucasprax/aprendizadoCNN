<!-----



Conversion time: 0.866 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β44
* Fri Oct 03 2025 19:57:18 GMT-0700 (PDT)
* Source doc: Documento sem título
* This is a partial selection. Check to make sure intra-doc links work.
----->



# **Análise Comparativa de CNNs para Classificação de Imagens Mamográficas (BIRADS)**

Este projeto implementa e avalia quatro arquiteturas de Redes Neurais Convolucionais (CNNs) pré-treinadas para a classificação de imagens mamográficas, seguindo a escala BIRADS (categorias 2, 3, 4 e 5). O objetivo é comparar o desempenho de diferentes modelos na identificação de achados em mamografias.


## **Sobre o Projeto**

O script treina, valida e testa os seguintes modelos de Deep Learning:



* **VGG16**
* **ResNet50**
* **InceptionV3**
* **EfficientNetB0**

Para cada arquitetura, o script realiza as seguintes etapas:



1. Carrega o modelo pré-treinado com pesos da ImageNet.
2. Congela as camadas convolucionais para aproveitar o aprendizado de transferência (*transfer learning*).
3. Adiciona novas camadas de classificação no topo do modelo base.
4. Treina o novo classificador utilizando o seu conjunto de dados.
5. Gera um **Relatório de Classificação** ao final da avaliação, contendo as métricas de Precisão, Revocação (Recall) e F1-Score para cada classe BIRADS.
6. Gera um gráfico comparativo da acurácia e da perda (loss) de validação de todos os modelos ao longo das épocas de treinamento.


## **Estrutura do Conjunto de Dados**

Para que o script funcione corretamente, as imagens devem estar organizadas em subpastas, onde cada subpasta representa uma classe BIRADS. O script foi projetado para encontrar automaticamente essas pastas.

A estrutura esperada é a seguinte:

/caminho/para/seu/dataset/

├── BIRADS 2 - AUMENTO DE DADOS/

│   ├── imagem_001.png

│   ├── imagem_002.png

│   └── ...

├── BIRADS 3 - AUMENTO DE DADOS/

│   ├── imagem_003.png

│   ├── imagem_004.png

│   └── ...

├── BIRADS 4 - AUMENTO DE DADOS/

│   ├── imagem_005.png

│   ├── imagem_006.png

│   └── ...

└── BIRADS 5 - AUMENTO DE DADOS/

│   ├── imagem_005.png

│   ├── imagem_006.png

│   └── ...

  **Nota**: Se o diretório especificado não for encontrado, o script criará uma estrutura de pastas de demonstração com imagens sintéticas para garantir a execução sem erros.


## **Pré-requisitos**

Certifique-se de ter o Python 3.7+ instalado. As seguintes bibliotecas são necessárias:



* TensorFlow
* Scikit-learn
* NumPy
* Matplotlib
* OpenCV


## **Como Usar**

Siga os passos abaixo para executar o projeto.

**Clone o repositório: \
**git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)

cd seu-repositorio



**Instale as dependências:** É recomendado criar um ambiente virtual. \
# Crie e ative um ambiente virtual (opcional)

python -m venv venv

source venv/bin/activate  # No Windows: venv\Scripts\activate

# Instale as bibliotecas

pip install tensorflow scikit-learn numpy matplotlib opencv-python



**Configure o caminho do dataset:** Abra o script Python e **altere a variável <code>data_dir</code>** para o caminho completo da sua pasta de imagens. \
# ⬇ O CAMINHO DAS PASTAS ⬇

data_dir = os.path.expanduser('~/caminho/completo/para/seu/dataset')



Execute o script: \
python nome_do_seu_script.py



## **Saída Esperada**

Durante a execução, o progresso do treinamento será exibido no terminal. Ao final:

**Relatórios no Terminal:** Para cada modelo, um relatório de classificação será impresso. \
==================== TREINANDO O MODELO: VGG16 ====================

...

### Relatório de Classificação para o Modelo VGG16

| Classe                      | precision | recall | f1-score | support |
|:----------------------------|----------:|-------:|---------:|--------:|
| BIRADS 2 - AUMENTO DE DADOS |      0.85 |   0.90 |     0.87 |      20 |
| BIRADS 3 - AUMENTO DE DADOS |      0.78 |   0.82 |     0.80 |      22 |
| ...                         |       ... |    ... |      ... |     ... |
 
**Gráfico Comparativo:** Uma imagem chamada `comparacao_modelos.png` será salva no diretório do projeto, mostrando os gráficos de acurácia e perda de validação.


## **Customização**

Você pode facilmente customizar os parâmetros de treinamento diretamente no script:



* `EPOCHS`: Altere o número de épocas de treinamento.
* `BATCH_SIZE`: Ajuste o tamanho do lote de imagens.
* `models_to_train`: Adicione ou remova modelos da análise.


## **Licença**

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.
