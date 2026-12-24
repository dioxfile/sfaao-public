# Treinar, transferir parâmetros e retomar no SFAAO 2.4.1

**PT-BR** · [English](../ENG/TRAINING-ENG.md) · [Índice](../README.md)

| Objetivo | Ação em IA → Treinar Modelo | O que você precisa |
|---|---|---|
| Começar um experimento | **Iniciar Treino** | Dataset disponível e destino novo |
| Repetir uma configuração | **Exportar SFAAO-HIPER** e **Importar SFAAO-HIPER** | JSON, dataset local e novo destino |
| Continuar uma execução interrompida | **Retomar Treinamento** | Pasta original com checkpoint válido |

## 1. Prepare a máquina

Para treino prolongado em CPU ou CUDA, ligue o computador à tomada, garanta ventilação e confira o espaço em disco. Reserve espaço para um checkpoint por época e para os artefatos finais. Use uma execução curta para estimar o tamanho real.

- **Windows 11.** Em Configurações → Sistema → Energia e bateria, ajuste a suspensão quando conectado à tomada para **Nunca** durante o treino, conforme a política local. Alternativamente, registre o valor anterior e execute `powercfg /change standby-timeout-ac 0` em um terminal administrativo autorizado. Confira o plano com `powercfg /query` e os tipos de suspensão disponíveis com `powercfg /a`. Considere Modern Standby se o computador apresentar esse modo. Confira a ação de fechar a tampa, a hibernação e, para armazenamento USB, a política de economia de energia do dispositivo.
- **Linux.** No painel de energia do ambiente gráfico, confira a suspensão automática quando conectado à energia, a hibernação e a ação da tampa. Se usar uma VM, confira também o hospedeiro.
- **Nos dois sistemas.** Mantenha o bloqueio de tela exigido pela instituição. Desligar o monitor é independente de suspender o computador. Após a execução, restaure os ajustes temporários. Se houver uma pausa longa, compare horários do monitor e do sistema antes de atribuir a demora à suspensão.

## 2. Configure um treino novo

1. Em **IA → Gerenciar Datasets**, confirme o cadastro e a disponibilidade da base. Em Linux, escolha a pasta visível no contêiner. Para o GPDS sintético, o cadastro pode se chamar `GPDS-Synthetic` e apontar para `/data/datasets/firmasSINTESISmanuscritas`.
2. Abra **IA → Treinar Modelo**. Escolha dataset, modo, backbone, função de perda, distância e dispositivo. Revise otimizador, taxa de aprendizagem, scheduler, amostragem, semente, épocas e parada antecipada. Consulte o [tutorial](TUTORIAL-PTBR.md) para as opções.
3. Se marcar **Usar pesos pré-treinados**, prepare o cache antes de trabalhar sem rede. O primeiro acesso pode consultar `download.pytorch.org` e seguir o redirecionamento para `download-r2.pytorch.org`. A porcentagem do download indica a transferência dos pesos. O monitor exibe as épocas depois que o processamento começa.
4. Informe um nome de modelo válido. Clique em **Selecionar Saída** e escolha a pasta **pai**. O SFAAO acrescenta o nome do modelo. Confira o caminho exibido e deixe o programa criar a subpasta. Se ela já existir ou estiver vinculada ao catálogo, escolha outro destino.
5. Clique em **Iniciar Treino**. Acompanhe o nome, o dataset, o diretório e a primeira época no monitor. Registre o dispositivo efetivo e guarde o histórico.

## 3. Reutilize uma configuração com SFAAO-HIPER

Na origem, selecione o dataset, ajuste os parâmetros e clique em **Exportar SFAAO-HIPER**. Salve o JSON. O formato `SFAAO-HIPER` versão `1.0` contém o nome e o perfil do dataset e os parâmetros. As imagens, os pesos e o estado do otimizador permanecem fora do JSON.

No destino, cadastre a base local com o mesmo nome, respeitando maiúsculas e minúsculas, e com o perfil correspondente. Clique em **Importar SFAAO-HIPER**. Confira o dispositivo e o diretório sugerido, sobretudo se o modelo anterior ainda estiver cadastrado. Se o dataset não estiver cadastrado ou disponível, o SFAAO bloqueia o início do treino. Confira o cadastro e o acesso à pasta local. Em seguida, importe o perfil novamente.

## 4. Cancele e retome entre sessões

1. Aguarde o término de uma época e a gravação do checkpoint. Use **Cancelar Treino**, confirme e aguarde o monitor indicar o cancelamento. Para testar a persistência, feche o SFAAO, abra novamente e faça login.
2. Em **IA → Treinar Modelo**, clique em **Retomar Treinamento**. Selecione a **pasta do experimento** que contém `configs/` e `checkpoints/`.
3. Confira modelo, dataset, modo, checkpoint, próxima época, total, melhor época, melhor EER e dispositivo. Confirme somente se os dados identificarem o experimento correto.
4. O treino continua na época seguinte à última época válida salva. O SFAAO recupera os hiperparâmetros do checkpoint e grava as configurações de retomada em `configs/resume_epoch_…/`, preservando as configurações originais. O monitor reapresenta o histórico já concluído.
5. Ao final, confira os artefatos e o cadastro no Gerenciador de Modelos. Verifique qual modelo está ativo antes de comparar assinaturas.

**Exemplo do DEB 2.4.1-3.** Um treino PAIR com BHSig260-B e ResNet18 foi interrompido durante a época 4 de 4. Após reabrir o programa, o checkpoint 3 restaurou o histórico de 1 a 3. Somente a época 4 foi executada nessa sessão. O total final foi de quatro épocas.

Se a retomada falhar, confira o caminho original do experimento, o arquivo `best_model.pth`, a pasta do dataset, o perfil e os checkpoints. O programa exige uma época válida anterior ao total solicitado. Preserve os originais e use apenas arquivos de procedência conhecida.

## 5. Interprete o encerramento

Em `metrics/training_metrics.json`, confira `epochs_requested`, `epochs_executed`, `best_epoch`, `best_eer`, `history` e `early_stopping`. A melhora exige EER de validação menor que o melhor EER anterior menos `min_delta`. A partir de `min_epochs`, o treino pode encerrar quando o contador de épocas sem melhora atingir `patience`.

Exemplo com cinco épocas solicitadas, mínimo de duas e paciência de três. Se o melhor EER ocorreu na primeira época e não houve melhora suficiente nas três seguintes, o treino pode concluir na quarta. Confira o contador registrado. A melhor época pode ser anterior à última.

O EER do treino descreve a validação do modelo. Para aplicar o modelo ao caso, siga a [calibração do protocolo selecionado](CALIBRATION-PTBR.md). Consulte [onde os arquivos ficam](INSTALLATION-PTBR.md) antes de exportar, mover ou copiar dados.


![Confirmação de retomada. A época 3 foi gravada e a próxima é a 4. A melhor época pode ser anterior ao checkpoint.](../MANUAL/PTBR/figures/22_resume.png)

[Referências sobre energia e suspensão](REFERENCES-PTBR.md)
