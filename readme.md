# Trabalho Prático Modulo Final

## Enunciado

O projeto visa explorar o potencial dos Conditional Variational Autoencoders (C-VAEs) para a geração de dados sintéticos baseados em classes específicas de imagens do dataset MNIST. O MNIST é um conjunto de dados composto por milhares de imagens de dígitos escritos à mão.

Para este trabalho prático, você desenvolverá uma C-VAEs para gerar novas imagens que se assemelhem aos dados originais. A C-VAEs será treinada para aprender as representações latentes dos dados e gerar amostras que imitam as características principais das imagens de entrada.

Será disponibilizado um Jupyter notebook (.ipynb) com o nome “trabalho_pratico_guia.ipynb” para auxiliar no desenvolvimento da C-VAE.

## Passo 1: Editar o script training_script.py disponibilizado
1. Construa o encoder (lembre que a entrada é uma imagem 28x28 Mnist)
2. Construa o decoder (a saída é também uma imagem 28x28)
3. Modifique predict_fn de modo que você realize uma predição sobre os dados de entrada.

Obs.: Os métodos predict_fn, input_fn, model_fn são utilizado pelo SageMaker endpoint para realizar a predição, tratar o input e carregar o modelo respectivamente.

## Passo 2: Criando um ambiente no SageMaker

1. Acesse o console da AWS e faça login como root
    > Caso não tenha uma conta na AWS crie uma nova conta.
    > Consulte o nível gratuito do SM [AQUI](https://aws.amazon.com/pt/pm/sagemaker/?gclid=CjwKCAjwl6-3BhBWEiwApN6_knt7Co9rU8YwhSbR4ePsaeYuzgex5QwFdWibp1jL53CM3YXZ5IT4EBoCoUkQAvD_BwE&trk=41368dcc-5040-4349-998b-a9c524544f65&sc_channel=ps&ef_id=CjwKCAjwl6-3BhBWEiwApN6_knt7Co9rU8YwhSbR4ePsaeYuzgex5QwFdWibp1jL53CM3YXZ5IT4EBoCoUkQAvD_BwE:G:s&s_kwcid=AL!4422!3!532488969034!e!!g!!sagemaker!12024811143!113992794377)
2. Nos serviços da AWS busque por SageMaker Studio e entre.
3. No Applications and IDEs -> Studio clique em *Create a SageMaker Domain*
4. Abra o studio criado e vá para JupyterLab e crie um novo espaço do JupyterLab
5. Depois de criado o espaço entre nele e na lateral direita superior clique em upload files e suba esse arquivo .ipynb e o training_script.py

