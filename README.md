# 🌱 AgroCheck

**Identificação de doenças em folhas de milho e batata com Inteligência Artificial**

### 👉 [Acesse o aplicativo: agrocheck.streamlit.app](https://agrocheck.streamlit.app)

> **Login de demonstração:** usuário `Maria Julia`, `Nathalia` ou `Isadora` · senha `12345`
>
> Se o app ficou um tempo sem acessos, ele pode levar até 1 minuto para "acordar" (hospedagem gratuita do Streamlit).

---

## Sobre o projeto

O AgroCheck é uma **Prova de Conceito (PoC)** desenvolvida para a disciplina **SIN 323 – Inteligência Artificial**
(Universidade Federal de Viçosa – Campus Rio Paranaíba). O usuário envia a foto de uma folha e o sistema indica
se a planta está saudável ou qual doença ela provavelmente tem, com o nível de confiança e orientações iniciais de manejo.

| Cultura | Classes |
|---|---|
| 🌽 Milho | Ferrugem-comum · Mancha cinzenta · Helmintosporiose · Saudável |
| 🥔 Batata | Pinta-preta · Requeima · Saudável |

## Resultados

- **96,6% de acurácia** no conjunto de teste (704 acertos em 729 imagens nunca vistas no treino)
- F1-score acima de 95% em 5 das 7 classes
- O ajuste fino (*fine-tuning*) elevou a acurácia de validação de 96,3% para 97,1%

## Como funciona

1. **Modelo:** MobileNetV2 pré-treinada no ImageNet (*transfer learning*), com aumento de dados e dropout,
   treinada no Google Colab (TensorFlow/Keras) em duas etapas: camada final e ajuste fino.
2. **Dados:** 4.824 imagens de folhas, divididas em treino (70%), validação (15%) e teste (15%), com pesos por classe.
3. **Aplicativo:** site em Python com Streamlit que redimensiona a foto para 224 × 224, executa o modelo e
   mostra o diagnóstico, as probabilidades e o manejo recomendado.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `app.py` | Aplicativo Streamlit (login, envio da foto, previsão e resultado) |
| `tratamentos.py` | Textos de sintomas e manejo de cada classe |
| `agrocheck_turbinado.keras` | Modelo treinado (7 classes) |
| `requirements.txt` | Bibliotecas necessárias |
| `AgroCheck_Treino_Milho_Batata.ipynb` | Caderno do Google Colab usado no treino |

## Rodar no computador

```bash
pip install -r requirements.txt
streamlit run app.py
```

O site abre em `http://localhost:8501`.

## Limitações

- O modelo foi treinado com fotos de **folhas isoladas**; fotos da lavoura inteira, com fundo complexo, reduzem a confiabilidade.
- Não há classe de rejeição: imagens que não são folhas de milho ou batata ainda recebem uma das 7 classes.
- O resultado é uma estimativa e **não substitui a avaliação de um engenheiro agrônomo**.

## Autoras

Maria Júlia Silva · Nathália Marques Lima · Isadora Fonseca da Silva
Orientação: Profa. Larissa Ferreira Rodrigues Moreira
