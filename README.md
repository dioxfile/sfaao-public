<p align="center">
  <img src="media/images/logo/SFAAO.png" alt="SFAAO" width="200">
</p>

<h1 align="center">SFAAO 2.4.1</h1>

[Manual em português](docs/MANUAL/PTBR/SFAAO_MANUAL_2.4.1_FINAL_PTBR.pdf) · [English manual](docs/MANUAL/ENG/SFAAO_MANUAL_2.4.1_FINAL_ENG.pdf) · [Documentação / Documentation](docs/README.md) · [Publicações / Publications](publications/README.md)

---


# Português — Brasil
## Apresentação

O **SFAAO 2.4.1** é uma plataforma computacional especializada no apoio à análise forense e científica de assinaturas manuscritas digitalizadas.

Integra técnicas de **Inteligência Artificial, Deep Learning, calibração estatística, comparação quantitativa e rastreabilidade**, oferecendo ferramentas para o exame técnico de assinaturas e a produção de documentação pericial.

O sistema foi desenvolvido para apoiar o trabalho de peritos grafoscopistas, pesquisadores e instituições que necessitam de procedimentos estruturados e reprodutíveis.

**O SFAAO não substitui o perito grafoscopista e não determina, isoladamente, a autenticidade jurídica de uma assinatura.**

<!-- SFAAO_241_LEGACY_PT_START -->
## Fundamentos, aplicações e pesquisa científica

### O que é o SFAAO?

O **SFAAO — Sistema Forense de Análise de Assinaturas Offline** é uma plataforma computacional voltada ao apoio técnico e científico na análise comparativa de assinaturas manuscritas digitalizadas.

O sistema foi concebido para auxiliar contextos de **perícia documental, pesquisa científica, validação biométrica e análise de similaridade de assinaturas**, combinando técnicas modernas de Inteligência Artificial com procedimentos de calibração estatística e rastreabilidade dos resultados.

O SFAAO não substitui o perito. Seu propósito é atuar como uma **ferramenta computacional de apoio à análise**, oferecendo métricas, evidências quantitativas e organização técnica do processo comparativo.

---

### Conceito

O SFAAO parte do princípio de que a comparação de assinaturas manuscritas pode ser apoiada por modelos computacionais capazes de extrair representações discriminativas das imagens e medir quantitativamente o grau de similaridade ou distância entre elas.

O sistema integra esse processamento a mecanismos de calibração, comparação individual e em lote, organização de casos e geração de documentação técnica.

---

### Objetivo

O principal objetivo do SFAAO é fornecer uma plataforma especializada para:

- apoiar análises de assinaturas manuscritas offline;
- organizar referências e assinaturas questionadas;
- executar comparações individuais e em lote;
- produzir métricas quantitativas de similaridade ou distância;
- permitir calibração estatística dos critérios de decisão;
- aumentar rastreabilidade, reprodutibilidade e padronização;
- apoiar produção de relatórios técnicos e científicos;
- possibilitar experimentação controlada com diferentes configurações de Inteligência Artificial.

---

### Problema que o SFAAO busca resolver

A análise de assinaturas manuscritas envolve grande variabilidade natural.

Uma mesma pessoa pode apresentar diferenças de forma, pressão, inclinação, velocidade, proporção e distribuição espacial entre assinaturas legítimas. Ao mesmo tempo, falsificações podem reproduzir visualmente diversos aspectos de uma assinatura verdadeira.

Isso torna inadequado depender apenas de comparações visuais simplificadas ou de um único valor de similaridade sem contexto estatístico.

O SFAAO foi desenvolvido para apoiar esse problema por meio de uma abordagem integrada que combina:

- análise computacional;
- Inteligência Artificial;
- comparação quantitativa;
- calibração estatística;
- rastreabilidade;
- organização de casos;
- documentação dos resultados.

---

### Por que o SFAAO é relevante?

O diferencial do SFAAO não está apenas na utilização de Deep Learning.

A plataforma foi projetada como um **ambiente completo de análise**, permitindo integrar treinamento, avaliação, calibração, comparação e documentação dentro de um fluxo único.

Entre seus recursos encontram-se suporte a diferentes famílias de redes neurais, estratégias de treinamento, funções de perda, métricas de comparação e procedimentos de avaliação.

Essa flexibilidade permite que o SFAAO seja utilizado tanto em **pesquisa científica** quanto em cenários profissionais que demandem controle metodológico e rastreabilidade.

---

### Principais características

- análise de assinaturas manuscritas offline;
- arquiteturas baseadas em Deep Learning;
- redes neurais siamesas e outras estratégias de treinamento;
- comparação por similaridade e distância;
- calibração estatística;
- avaliação de FAR, FRR e EER;
- comparação individual e em lote;
- gerenciamento estruturado de casos;
- suporte a múltiplas configurações de modelos;
- geração de resultados e relatórios;
- rastreabilidade dos experimentos;
- execução local;
- versões homologadas para Linux e Windows.

---

### Aplicações

O SFAAO possui potencial de aplicação em:

- perícia documental;
- grafoscopia assistida por computador;
- universidades e centros de pesquisa;
- laboratórios de Inteligência Artificial;
- estudos de biometria comportamental;
- instituições públicas;
- órgãos de investigação;
- ambientes jurídicos;
- pesquisa em reconhecimento de padrões;
- desenvolvimento e avaliação de novos métodos de verificação de assinaturas.

---

### Pesquisa científica

O desenvolvimento do SFAAO é acompanhado por pesquisa científica relacionada à verificação de assinaturas offline, Deep Learning, redes neurais siamesas, calibração estatística e mitigação de diferenças entre populações de dados.

O manuscrito relacionado à metodologia científica do SFAAO foi submetido ao **IEEE Access**, passou por **avaliação por pares (peer review)** e teve sua **versão revisada ressubmetida à revista** para decisão editorial.

> **Situação editorial:** avaliação por pares realizada; versão revisada ressubmetida ao IEEE Access, aguardando decisão editorial.

A publicação é esperada, mas depende da confirmação formal de aceitação. Após a publicação, esta seção será atualizada com a referência bibliográfica oficial e o DOI.

---

### Propriedade Intelectual

O software SFAAO possui registro de programa de computador.

📄 **Documento de registro:**  
[Consultar registro do software](publications/software-registration/SFAAO-REGISTRO.pdf)

Este repositório é exclusivamente público e informativo.

**O código-fonte proprietário, modelos, mecanismos internos de segurança, infraestrutura de licenciamento, ativos administrativos e demais componentes confidenciais não são distribuídos neste repositório.**

Informações adicionais relacionadas à propriedade intelectual serão divulgadas conforme a evolução dos respectivos processos de proteção.

---
<!-- SFAAO_241_LEGACY_PT_END -->

## Novidades da versão 2.4.1

- Escolha português ou inglês no primeiro acesso, no login ou na janela principal. Reinicie o aplicativo para aplicar a mudança.
- Exporte e importe configurações de treinamento com **SFAAO-HIPER**. O arquivo JSON contém os parâmetros. As imagens e os pesos permanecem na máquina de origem.
- Para continuar um treino interrompido, selecione a pasta do experimento em **Retomar Treinamento**. O programa continua na época seguinte à do último checkpoint válido.
- Consulte datas e históricos no horário local e confira as taxas de erro no ponto de EER nos gráficos RC e RO.

[Instalação](docs/PTBR/INSTALLATION-PTBR.md) · [Treinamento e retomada](docs/PTBR/TRAINING-PTBR.md) · [Calibração, FAR, FRR e EER](docs/PTBR/CALIBRATION-PTBR.md) · [Notas da versão](docs/RELEASE/RELEASE-PTBR.md) · [Histórico da versão 2.4.0](docs/RELEASE_2.4.0_PTBR_EN.md)

## Interface principal

![Janela principal do SFAAO 2.4.1 em português](docs/MANUAL/PTBR/figures/02_main_admin.png)

[Veja as 30 figuras de cada edição do manual](docs/MANUAL/README.md). As telas usam dados de demonstração.

## Vinte critérios grafoscópicos

O SFAAO mantém uma interface dedicada aos **20 critérios grafoscópicos**, integrando a avaliação especializada ao fluxo de trabalho computacional.

Essa funcionalidade reforça a participação do especialista na análise e na documentação dos elementos grafoscópicos.


## Inteligência Artificial

O SFAAO oferece diferentes configurações para pesquisa, treinamento e avaliação de modelos de análise de assinaturas.

**Arquiteturas disponíveis:** ResNet18, ResNet34, ResNet50, EfficientNet-B0, ConvNeXt-Tiny e MobileNetV3.

**Modos de treinamento:** PAIR, TRIPLET e CLASSIFICATION.

**Funções de perda:** Contrastive, Cosine Contrastive, Triplet e ArcFace.

**Métricas de comparação:** similaridade cosseno e distância euclidiana.

O ambiente também contempla configurações de embeddings, treinamento, validação e avaliação quantitativa.

## Protocolos e calibração

O SFAAO distingue dois contextos metodológicos:

**Protocolo forense:** depende da classificação especializada das assinaturas questionadas pelo perito grafoscopista. A calibração ocorre após essa etapa.

**Protocolo científico:** permite a utilização de impostores externos provenientes de bases de dados de pesquisa, de acordo com o desenho experimental.

Essa distinção é essencial para interpretar corretamente os resultados e evitar confundir avaliação científica com conclusão pericial.

## Comparação de assinaturas

A interface de comparação disponibiliza quatro operações:

1. **Comparação Individual (LORO/A4)** — avaliação consolidada segundo o contexto de calibração aplicável.
2. **Inspecionar Score Pairwise** — exame quantitativo de uma comparação entre assinaturas, sem decisão técnica isolada.
3. **Comparar em Lote** — processamento de múltiplas comparações.
4. **Atualizar Contexto** — atualização das informações utilizadas na comparação.


Na abordagem LORO/A4, a decisão técnica consolidada não deve ser confundida com o score individual de inspeção pairwise.

## Laudos e rastreabilidade

O SFAAO permite a elaboração de relatórios técnicos em **PDF e DOCX**, apoiando a documentação das análises e a organização dos resultados.

A rastreabilidade dos procedimentos e das configurações utilizadas é parte importante do fluxo técnico do sistema.

### Galeria da versão 2.4.1

![Configuração do treinamento](docs/MANUAL/PTBR/figures/11_training.png)

![Retomada do treinamento](docs/MANUAL/PTBR/figures/22_resume.png)

![Calibração](docs/MANUAL/PTBR/figures/13_calibration.png)

[Ver as 30 figuras em português](GALERIA-PTBR.md)

<!-- SFAAO_241_INSTITUTIONAL_PT_START -->
## Informações institucionais e contato

### Vídeos

Demonstrações em vídeo serão adicionadas futuramente em:

`media/videos/`

Os vídeos poderão apresentar fluxos operacionais do sistema sem exposição de código-fonte ou componentes proprietários.

---

### Contato

Para informações institucionais, científicas, acadêmicas ou comerciais relacionadas ao SFAAO:

- **Telefone / WhatsApp:** +55 (65) 99946-5280
- **E-mail:** [dioxfile@gmail.com](mailto:dioxfile@gmail.com)
- **GitHub:** [github.com/dioxfile](https://github.com/dioxfile)
- **LinkedIn:** [linkedin.com/in/dioxfile](https://www.linkedin.com/in/dioxfile/)

---

### Aviso

O SFAAO é uma ferramenta de apoio computacional.

Resultados produzidos por sistemas de Inteligência Artificial devem ser interpretados dentro do protocolo aplicado e, em contextos periciais, avaliados por profissionais tecnicamente habilitados.

---
<!-- SFAAO_241_INSTITUTIONAL_PT_END -->

## Segurança e licenciamento

O SFAAO utiliza mecanismos de licenciamento e verificação de integridade, com execução local.

As ferramentas administrativas de emissão de licenças, chaves privadas e demais componentes restritos não fazem parte deste repositório público.

## Plataformas

O SFAAO 2.4.1 está disponível para Windows (EXE) e Linux (DEB e RPM). Os três instaladores incluem suporte a CPU e CUDA. No Windows, os testes abrangeram CPU e GPU NVIDIA GeForce RTX 5070. No Linux, os testes foram realizados em CPU. A homologação em GPU NVIDIA física no Linux permanece pendente.

Este repositório apresenta informações institucionais e técnicas. Não distribui o código-fonte proprietário nem os instaladores comerciais.

## Propriedade intelectual

O software SFAAO possui registro junto ao Instituto Nacional da Propriedade Industrial (INPI).

[Consultar documento de registro do software](publications/software-registration/SFAAO-REGISTRO.pdf).

---

---

# English
## Overview

**SFAAO 2.4.1 — Forensic System for Offline Signature Analysis** is a specialized computational platform supporting forensic and scientific examination of digitized handwritten signatures.

It combines **Artificial Intelligence, Deep Learning, statistical calibration, quantitative comparison, and traceability** in a structured analytical workflow.

The platform is designed to assist forensic handwriting examiners, researchers, and institutions requiring reproducible technical procedures.

**SFAAO does not replace a qualified forensic examiner and does not independently establish the legal authenticity of a signature.**

<!-- SFAAO_241_LEGACY_EN_START -->
## Background, Applications and Scientific Research

### What is SFAAO?

**SFAAO — Forensic System for Offline Signature Analysis** is a computational platform designed to support technical and scientific analysis of digitized handwritten signatures.

The system was created to support **forensic document examination, scientific research, biometric validation and signature similarity analysis**, combining modern Artificial Intelligence techniques with statistical calibration and result traceability.

SFAAO is not intended to replace a forensic examiner. Its role is to operate as a **computational decision-support tool**, providing quantitative metrics, structured evidence and technical organization for the comparison process.

---

### Concept

SFAAO is based on the principle that handwritten signature comparison can be supported by computational models capable of extracting discriminative image representations and quantitatively measuring similarity or distance between signatures.

The platform integrates this processing with calibration procedures, individual and batch comparison, case organization and technical documentation.

---

### Objective

The main objective of SFAAO is to provide a specialized platform for:

- supporting offline handwritten signature analysis;
- organizing reference and questioned signatures;
- performing individual and batch comparisons;
- producing quantitative similarity or distance measurements;
- statistically calibrating decision criteria;
- improving traceability, reproducibility and standardization;
- supporting technical and scientific reporting;
- enabling controlled experimentation with Artificial Intelligence configurations.

---

### The problem SFAAO addresses

Handwritten signatures present substantial natural variability.

The same person may produce legitimate signatures with differences in shape, inclination, proportion and spatial organization. At the same time, skilled forgeries may reproduce several visual characteristics of genuine signatures.

For this reason, relying exclusively on simplified visual comparison or on a single uncalibrated similarity value may be insufficient.

SFAAO addresses this challenge through an integrated approach combining:

- computational analysis;
- Artificial Intelligence;
- quantitative comparison;
- statistical calibration;
- traceability;
- case organization;
- technical documentation.

---

### Why SFAAO matters

SFAAO is not simply a Deep Learning model.

It was designed as a **complete analysis environment**, integrating training, evaluation, calibration, comparison and documentation within a unified workflow.

The platform supports different neural-network families, training strategies, loss functions, comparison metrics and evaluation procedures.

This flexibility allows SFAAO to support both **scientific research** and professional environments that require methodological control and traceability.

---

### Main features

- offline handwritten signature analysis;
- Deep Learning architectures;
- Siamese neural networks and additional training strategies;
- similarity and distance comparison;
- statistical calibration;
- FAR, FRR and EER evaluation;
- individual and batch comparison;
- structured case management;
- multiple model configurations;
- result and report generation;
- experiment traceability;
- local execution;
- validated Linux and Windows versions.

---

### Applications

Potential application areas include:

- forensic document examination;
- computer-assisted handwriting examination;
- universities and research centers;
- Artificial Intelligence laboratories;
- behavioral biometrics;
- public institutions;
- investigative organizations;
- legal environments;
- pattern-recognition research;
- development and evaluation of signature-verification methods.

---

### Scientific research

SFAAO development is accompanied by scientific research on offline signature verification, Deep Learning, Siamese neural networks, statistical calibration and dataset-shift mitigation.

The manuscript related to SFAAO's scientific methodology was submitted to **IEEE Access**, underwent **peer review**, and its **revised version has been resubmitted** for an editorial decision.

> **Editorial status:** peer review completed; revised manuscript resubmitted to IEEE Access, awaiting an editorial decision.

Publication is anticipated but remains subject to formal editorial acceptance. Once published, this section will be updated with the official bibliographic reference and DOI.

---

### Intellectual Property

SFAAO is protected by a registered computer program.

📄 **Software registration document:**  
[View software registration](publications/software-registration/SFAAO-REGISTRO.pdf)

This repository is exclusively public and informational.

**Proprietary source code, trained models, internal security mechanisms, licensing infrastructure, administrative assets and confidential components are not distributed through this repository.**

Additional intellectual-property information will be disclosed according to the progress of the corresponding protection procedures.

---
<!-- SFAAO_241_LEGACY_EN_END -->

## What's New in Version 2.4.1

- Choose Portuguese or English during initial setup, at sign-in or in the main window. Restart the application to apply the change.
- Export and import training settings with **SFAAO-HIPER**. The JSON file contains the parameters. Images and weights stay on the original computer.
- To continue an interrupted run, select the experiment folder in **Resume Training**. Training continues at the epoch after the last valid checkpoint.
- View timestamps in local time and check error rates at the EER operating point in the RC and RO charts.

[Installation](docs/ENG/INSTALLATION-ENG.md) · [Training and resuming](docs/ENG/TRAINING-ENG.md) · [Calibration, FAR, FRR and EER](docs/ENG/CALIBRATION-ENG.md) · [Release notes](docs/RELEASE/RELEASE-ENG.md) · [Version 2.4.0 history](docs/RELEASE_2.4.0_PTBR_EN.md)

## Main Interface

![SFAAO 2.4.1 main window in English](docs/MANUAL/ENG/figures/02_main_admin.png)

[Browse all 30 figures in each edition of the manual](docs/MANUAL/README.md). The screenshots use demonstration data.

## Twenty Graphoscopic Criteria

SFAAO provides a dedicated interface for **20 graphoscopic criteria**, integrating specialist assessment into the computational forensic workflow.


## Artificial Intelligence

SFAAO supports multiple architectures and training configurations for handwritten signature analysis.

**Architectures:** ResNet18, ResNet34, ResNet50, EfficientNet-B0, ConvNeXt-Tiny, and MobileNetV3.

**Training modes:** PAIR, TRIPLET, and CLASSIFICATION.

**Loss functions:** Contrastive, Cosine Contrastive, Triplet, and ArcFace.

**Comparison metrics:** cosine similarity and Euclidean distance.

Additional capabilities include configurable embeddings, training parameters, validation procedures, and quantitative evaluation.

## Forensic and Scientific Protocols

**Forensic protocol:** questioned-signature classification is performed by a qualified forensic handwriting examiner before calibration.

**Scientific protocol:** external impostors from research datasets may be used according to the experimental design.

The two protocols must not be treated as methodologically interchangeable.

## Signature Comparison

Four main operations are available:

1. **Individual Comparison (LORO/A4)** — consolidated evaluation within the applicable calibration context.
2. **Inspect Pairwise Score** — quantitative inspection without an independent technical decision.
3. **Batch Comparison** — processing multiple comparisons.
4. **Refresh Context** — updating the active comparison context.


A consolidated LORO/A4 technical result must not be confused with an individual pairwise inspection score.

## Reports and Traceability

SFAAO supports **PDF and DOCX** technical reporting, helping document analyses, configurations, and results.

### Version 2.4.1 gallery

![Training settings](docs/MANUAL/ENG/figures/11_training.png)

![Resuming a training run](docs/MANUAL/ENG/figures/22_resume.png)

![Calibration](docs/MANUAL/ENG/figures/13_calibration.png)

[Browse all 30 figures in English](GALLERY-ENG.md)

<!-- SFAAO_241_INSTITUTIONAL_EN_START -->
## Institutional Information and Contact

### Videos

Demonstration videos will be progressively added under:

`media/videos/`

Videos may present operational workflows without exposing source code or proprietary components.

---

### Contact

For institutional, scientific, academic or commercial information about SFAAO:

- **Phone / WhatsApp:** +55 (65) 99946-5280
- **E-mail:** [dioxfile@gmail.com](mailto:dioxfile@gmail.com)
- **GitHub:** [github.com/dioxfile](https://github.com/dioxfile)
- **LinkedIn:** [linkedin.com/in/dioxfile](https://www.linkedin.com/in/dioxfile/)

---

### Disclaimer

SFAAO is a computational support tool.

Results produced by Artificial Intelligence systems must be interpreted according to the applied protocol and, in forensic contexts, evaluated by technically qualified professionals.

---

<p align="center">
  <strong>SFAAO — Artificial Intelligence applied to offline handwritten signature analysis.</strong>
</p>
<!-- SFAAO_241_INSTITUTIONAL_EN_END -->

## Security and Licensing

The software includes licensing and integrity-verification mechanisms and supports local execution.

Administrative license-generation tools, private keys, and restricted proprietary materials are excluded from this public repository.

## Supported Distributions

SFAAO 2.4.1 is available for Windows (EXE) and Linux (DEB and RPM). All three installers include CPU and CUDA support. Windows tests covered CPU execution and an NVIDIA GeForce RTX 5070. Linux tests covered CPU execution. Validation on a physical NVIDIA GPU under Linux is pending.

This repository provides public product documentation and does not distribute proprietary source code or commercial installers.

## Intellectual Property

SFAAO software registration documentation is available through the Brazilian National Institute of Industrial Property (INPI).

[View software registration documentation](publications/software-registration/SFAAO-REGISTRO.pdf).

---

**SFAAO 2.4.1 — Forensic System for Offline Signature Analysis**
