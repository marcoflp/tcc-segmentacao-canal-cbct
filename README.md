# Segmentação automática do canal alveolar inferior em tomografias de feixe cônico (CBCT) com aprendizado profundo

**Qualidade e custo de inferência em um computador pessoal**

Trabalho de Conclusão de Curso — Bacharelado em Ciência da Computação, IFSUL (Campus Passo Fundo)
Autor: Marco Antônio Dias Felipi · Orientação: Prof. João Mário Brezolin

> **Status:** em andamento. Este repositório reúne, por enquanto, a descrição do problema e a metodologia. Código, resultados e modelos treinados serão publicados nas próximas etapas.

---

## Contexto

Na avaliação para implantes dentários na mandíbula, a localização do canal alveolar inferior (por onde passa o nervo alveolar inferior) é uma etapa crítica do laudo de tomografias de feixe cônico (CBCT). O exame gera centenas de cortes, e a identificação manual do canal em cada um deles consome tempo do especialista.

## Objetivo

Desenvolver e aprimorar um modelo de aprendizado profundo que segmente automaticamente o canal alveolar inferior em volumes de CBCT, com foco em:

- **qualidade de segmentação** adequada para apoiar o especialista na elaboração do laudo;
- **custo de inferência** compatível com um computador pessoal, sem depender de GPU de alto desempenho.

O sistema é proposto como **ferramenta de apoio**, e não como ferramenta diagnóstica.

## Dados

- **Dataset:** ToothFairy2 (MICCAI 2024), conjunto público de volumes de CBCT com anotações de estruturas maxilofaciais, incluindo o canal alveolar inferior.
- Os dados **não** são redistribuídos neste repositório. O acesso deve ser solicitado diretamente na fonte oficial ([AImageLab — ditto.ing.unimore.it](https://ditto.ing.unimore.it)), conforme os termos de uso do dataset.

## Metodologia

1. **Preparação dos dados:** seleção das classes de interesse e organização dos volumes no formato esperado pelos modelos.
2. **Baseline — nnU-Net 2D:** treinamento de um modelo de referência com o framework nnU-Net em configuração 2D.
3. **Abordagem 2.5D (implementação própria):** modelo baseado em U-Net que recebe, como canais de entrada, o corte de interesse e as fatias vizinhas, incorporando contexto volumétrico com custo menor que uma abordagem 3D completa.
4. **Avaliação:** comparação entre as abordagens quanto à qualidade de segmentação e ao custo de inferência em hardware de uso pessoal.

## Ambiente

- Treinamento: GPU em nuvem (Kaggle / Google Colab).
- Testes de inferência: notebook pessoal (AMD Ryzen 7 7735HS, NVIDIA RTX 4050 6 GB, 16 GB de RAM).

## Próximas etapas

- [ ] Retreino dos modelos e medições de qualidade e custo de inferência
- [ ] Publicação do código de treinamento e inferência
- [ ] Publicação dos resultados e comparação entre as abordagens

## Licença

A definir.
