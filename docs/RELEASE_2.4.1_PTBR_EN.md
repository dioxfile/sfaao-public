# SFAAO 2.4.1 · Notas de lançamento / Release notes

[Português](#português) · [English](#english) · [Documentação / Documentation](README.md) · [Mídia / Media](../media/README.md)

## Português

**Windows K09 e Linux revisão 3** · 23 de dezembro de 2026

### Mudanças para o usuário

- Selecione português do Brasil ou inglês dos Estados Unidos no primeiro acesso, no login ou na janela principal. Reinicie o programa para aplicar a escolha.
- Use SFAAO-HIPER para transferir parâmetros por JSON. O cadastro da base deve existir na instalação de destino. Para continuar o mesmo experimento, selecione a pasta original em **Retomar Treinamento**.
- A seleção de saída verifica destinos ocupados. A versão Linux reconhece caminhos absolutos POSIX. O Gerenciador de Modelos distingue cadastro e ativação.
- Datas de cadastro e históricos seguem a hora local. Os gráficos RC e RO indicam as taxas observadas no ponto de EER. A revisão de pacotes históricos compatíveis pode gerar visualizações temporárias no idioma escolhido.
- No Linux, a preparação da imagem pode ocorrer durante o licenciamento ou com `sfaao --prepare`. A auditoria completa usa `sfaao --verify`. A revisão 3 prefere IPv4 dentro do contêiner. Pesos pré-treinados ausentes do cache ainda podem exigir rede.

### O que foi testado

Em Windows 11, houve execução em CPU e em GPU NVIDIA GeForce RTX 5070. Em Linux Mint, Debian e Rocky Linux, os testes em CPU cobriram em conjunto instalação, licenciamento, interface, dados persistentes, treinamento e operação pericial. O teste de retomada da revisão 3 no Debian restaurou três épocas do BHSig260-B e completou a quarta. Os ensaios do Rocky com a imagem C08FIX1 incluíram os protocolos forense e científico.

O suporte CUDA 13.0 está incluído nos pacotes Linux. A homologação em GPU NVIDIA física no Linux segue pendente. Os ensaios de software não estabelecem desempenho biométrico para novos dados.

[Instalação, caminhos e hashes](PTBR/INSTALLATION-PTBR.md) · [Treinamento](PTBR/TRAINING-PTBR.md) · [Manual](MANUAL/PTBR/SFAAO_MANUAL_2.4.1_FINAL_PTBR.pdf)

## English

**Windows K09 and Linux revision 3** · December 23, 2026

### Changes for users

- Select Brazilian Portuguese or US English at first use, at sign-in or in the main window. Restart the application to apply the change.
- Use SFAAO-HIPER to transfer settings in JSON. Register the dataset on the destination machine first. To continue the same experiment, choose its original folder under **Resume Training**.
- Output validation checks for existing destinations. Linux accepts absolute POSIX paths. AI Model Manager distinguishes registration from activation.
- Registration and history timestamps use local time. RC and RO plots indicate the observed rates at the EER operating point. Compatible historical packages can produce temporary views in the selected language.
- On Linux, licensing or `sfaao --prepare` can prepare the image. Run `sfaao --verify` for a full audit. Revision 3 prefers IPv4 inside the container. Pretrained weights missing from the cache may still require network access.

### Test coverage

Windows 11 tests included CPU and an NVIDIA GeForce RTX 5070. CPU tests across Linux Mint, Debian and Rocky Linux covered installation, licensing, the graphical interface, persistent data, training and forensic operations. The revision 3 resume test on Debian restored three BHSig260-B epochs and completed the fourth. Rocky tests using the C08FIX1 image included the forensic and scientific protocols.

The Linux packages include CUDA 13.0 support. Validation on physical NVIDIA GPU hardware under Linux is still pending. Software tests do not establish biometric performance on new data.

[Installation, paths and hashes](ENG/INSTALLATION-ENG.md) · [Training](ENG/TRAINING-ENG.md) · [Manual](MANUAL/ENG/SFAAO_MANUAL_2.4.1_FINAL_ENG.pdf)

---

[Histórico / Archive · SFAAO 2.4.0](RELEASE/RELEASE_2.4.0_PTBR_EN.md) · [Início / Home](../README.md)
