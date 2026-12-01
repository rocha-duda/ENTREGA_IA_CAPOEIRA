# Sistema de IA para Reconhecimento de Golpes de Capoeira

## Descrição

Este projeto implementa um sistema de Inteligência Artificial para reconhecimento temporal de golpes de capoeira em vídeo.

O pipeline utiliza estimativa de pose corporal e modelos temporais para:

1. extrair os keypoints do corpo;
2. identificar regiões candidatas a movimentos;
3. verificar se o segmento corresponde a um golpe;
4. classificar o golpe detectado.

### Pipeline

Vídeo → YOLO26x Pose → Exp10B (segmentação) → Exp12 (Ginga x Golpe) → Exp11 (classificação do golpe)

## Classes reconhecidas

O classificador final reconhece oito classes:

- Martelo
- Queixada
- Armada
- Benção
- Cabeçada
- Joelhada
- Meia-lua de compasso
- Meia-lua

## Estrutura da entrega

```text
entrega_ia/
├── capoeira_ai_inference.ipynb
├── README.md
├── requirements.txt
├── yolo26x-pose.pt
└── models/
    ├── exp10b_live_segmentation.joblib
    ├── exp11_segmented_lstm_best.pt
    └── exp12_ginga_strike_verifier.pt
```

## Arquivos principais

- `capoeira_ai_inference.ipynb`: código do sistema de IA e fluxo de inferência.
- `yolo26x-pose.pt`: modelo de estimativa de pose utilizado para extração dos 17 keypoints corporais.
- `exp10b_live_segmentation.joblib`: modelo e parâmetros usados na segmentação temporal dos candidatos.
- `exp12_ginga_strike_verifier.pt`: modelo binário responsável por verificar se um candidato corresponde a Ginga ou Golpe.
- `exp11_segmented_lstm_best.pt`: modelo LSTM responsável por classificar o golpe entre as oito classes.
- `requirements.txt`: dependências necessárias para execução.

## Entrada

A entrada do sistema é um arquivo de vídeo contendo uma pessoa executando movimentos de capoeira.

O vídeo é analisado a 20 FPS para manter compatibilidade com a configuração utilizada nos experimentos.

## Saída

Para cada golpe confirmado, o sistema retorna:

- instante inicial do evento;
- instante final do evento;
- classe prevista;
- confiança da classificação;
- detector que originou o candidato temporal.

Exemplo:

```text
event_id: 1
start_time: 12.95
end_time: 13.62
class: martelo
confidence: 0.97
trigger: BODY
```

## Execução

### 1. Instalar as dependências

Recomenda-se Python 3.11.

```bash
pip install -r requirements.txt
```

Para execução com GPU NVIDIA, o PyTorch deve ser instalado com suporte a CUDA conforme as instruções oficiais da versão utilizada no computador.

### 2. Verificar os modelos

Antes da execução, confirme que os arquivos estão organizados conforme a estrutura apresentada acima.

### 3. Executar

Abra:

```text
capoeira_ai_inference.ipynb
```

em Jupyter Notebook, JupyterLab, VS Code ou Google Colab e execute as células em sequência.

Ao selecionar um vídeo de entrada, o notebook executará automaticamente o pipeline de inferência e apresentará os eventos detectados.

## Observações

O código entregue contém apenas os componentes necessários ao funcionamento do sistema de Inteligência Artificial.

Não são necessários para a execução desta entrega:

- interface gráfica;
- banco de dados;
- ambiente virtual (`venv`);
- dataset utilizado no treinamento;
- notebooks de experimentos intermediários;
- código da aplicação de demonstração.

Os pesos treinados são incluídos porque fazem parte do sistema necessário para produzir as previsões.
