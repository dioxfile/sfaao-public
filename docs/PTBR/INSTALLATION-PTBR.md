# Instalação e atualização do SFAAO 2.4.1

**PT-BR** · [English](../ENG/INSTALLATION-ENG.md) · [Índice](../README.md)

## 1. Escolha o instalador

Use **um** instalador por sistema. Os três incluem suporte a CPU e CUDA. A validação em GPU física foi feita no Windows com NVIDIA GeForce RTX 5070. Os testes Linux desta versão cobriram CPU. A execução Linux em GPU NVIDIA continua pendente.

| Pacote | Bytes | SHA-256 |
|---|---:|---|
| `01_DEB/sfaao_2.4.1-3_amd64.deb` | 3371114832 | `53a8df81addb0474b946e2644d1c47695424244361d9c868039877f7e96a6124` |
| `02_RPM/sfaao-2.4.1-3.x86_64.rpm` | 3371120784 | `64e77f107f6bac982836bde3e8b354de9cb24c7d00a51590d22c6dbe283a1325` |
| `03_WINDOWS/SFAAO_Setup_2.4.1_Windows_CPU_CUDA.exe` | 1848693570 | `3dcca0fa42c88deede9b7871816f0c50342f2959b6b8ac447567a67f31ef0906` |

SHA-256 · `06_CHECKSUMS/SHA256SUMS.txt`

`9f090c7b60bf26d9843d094fdcaaa826021513191d9143ffe11badd951287e85`

Os comandos abaixo partem da pasta `SFAAO_DISTRIBUTION_2.4.1_FINAL`. No Linux, o pacote inclui a imagem OCI local. Reserve espaço para o pacote, o TAR instalado, a imagem carregada na conta e os dados de trabalho. O TAR sozinho tem 6.666.658.304 bytes. Confira o espaço em `/` e em `/home` com `df -h / "$HOME"`.

## 2. Confira os arquivos

Confira o SHA-256 do instalador com o valor de referência obtido por um canal de confiança. Se houver divergência, interrompa a instalação e solicite uma cópia íntegra. O hash identifica o conteúdo. A autenticidade da origem depende de como você obteve a referência.

**Linux** · Para conferir a distribuição completa, execute os dois comandos e confira os três resultados.

```bash
sha256sum 06_CHECKSUMS/SHA256SUMS.txt
sha256sum -c 06_CHECKSUMS/SHA256SUMS.txt
```

**Windows** · No PowerShell, compare o campo Hash com o valor do EXE.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\03_WINDOWS\SFAAO_Setup_2.4.1_Windows_CPU_CUDA.exe'
```

## 3. Atualize com os dados preservados

Encerre o aplicativo após concluir ou cancelar o treino. Confira o último checkpoint salvo. Faça um backup consistente do armazenamento operacional, incluindo banco e arquivos auxiliares SQLite, casos, modelos, calibrações, laudos, metadados e licença. Inclua dados externos utilizados pelos projetos. Confira se o backup pode ser restaurado. Guarde os arquivos sob o mesmo controle de acesso dos originais.

Instale a atualização sobre a versão anterior quando compatível. Os testes de atualização no Linux abrangeram a passagem de 2.4.1-2 para 2.4.1-3. Evite scripts de limpeza de versões antigas. Depois da atualização, confirme o idioma, a licença, o usuário, as bases disponíveis e o modelo ativo antes de trabalhar com casos.

## 4. Windows 11

1. Execute o EXE conferido. Siga o instalador e abra o SFAAO pelo atalho instalado.
2. Se precisar de ativação, use os utilitários de solicitação e instalação de licença da instalação Windows no equipamento de destino. Encaminhe ao emissor autorizado apenas o pedido gerado. Instale a licença devolvida para esse equipamento.
3. Em uma instalação sem usuários, crie o primeiro administrador. Se o ambiente já tiver usuários, acesse sua conta.
4. Para usar CUDA, confira a disponibilidade da GPU no ambiente de execução e verifique o dispositivo registrado no treino.

No Windows, os utilitários são `sfaao-license-request.cmd` e `sfaao-license-install.cmd`. Confira os dados persistentes em `C:\ProgramData\SFAAO`.

## 5. Linux Mint, Debian e Rocky Linux

Use uma sessão gráfica com X11 disponível e um runtime de contêiner configurado para a sua conta. O fluxo foi testado com Podman rootless. O inicializador também prevê Docker. Para o primeiro uso com Podman, confira `podman info` na conta que abrirá o aplicativo.

Escolha o comando da sua distribuição.

**Pacote DEB · amd64**

```bash
sudo apt install ./01_DEB/sfaao_2.4.1-3_amd64.deb
```

**Pacote RPM · x86_64**

```bash
sudo dnf install ./02_RPM/sfaao-2.4.1-3.x86_64.rpm
```

Execute os comandos de cliente **sem sudo**. A conferência completa é opcional e lê o TAR inteiro. A preparação antecipa a primeira carga da imagem local e pode levar alguns minutos.

```bash
sfaao --verify
sfaao --prepare
```

Os resultados esperados são `SFAAO_PACKAGE_VERIFY_OK` e `SFAAO_IMAGE_PREPARED_OK`. Com o mesmo armazenamento e o ID esperado, a próxima execução reutiliza a imagem. A primeira importação local do TAR e o download dos pesos de um backbone são operações diferentes.

## 6. Ative e abra no Linux

Se já possui uma licença válida instalada para esse ambiente, execute `sfaao`. Caso precise de uma licença, gere o pedido na máquina de destino.

```bash
sfaao-license-request "$HOME/SFAAO_LICENSE_REQUEST.json"
```

Envie apenas esse JSON ao emissor autorizado. Após receber a licença, substitua o nome de exemplo pelo arquivo recebido. Os comandos de licenciamento também podem preparar a imagem local.

```bash
sfaao-license-install "$HOME/Downloads/license.sfaao"
sfaao
```

Uma licença Windows pode ser recusada no Linux do mesmo computador. Gere o pedido no sistema que executará o aplicativo. O login do usuário é uma etapa separada.

## 7. Localize seus dados no Linux

A raiz padrão é `~/.local/share/SFAAO/runtime/`. Quando definido, `XDG_DATA_HOME` substitui `~/.local/share`. Alterá-lo pode mudar também o armazenamento do Podman. Confira `readlink -f "$HOME/SFAAO_Data"` antes de copiar arquivos. Um atalho preexistente pode apontar para outra instalação.

| Pasta sob a raiz do runtime | Contêiner | Finalidade |
|---|---|---|
| `storage` | `/opt/sfaao/storage` | Banco, licença e casos |
| `security_state` | `/opt/sfaao/security/state` | Estado de segurança |
| `data/datasets` | `/data/datasets` | Bases de dados |
| `data/images` | `/data/images` | Imagens para entrada |
| `data/models` | `/data/models` | Pacotes para importar |
| `models/custom` | `/opt/sfaao/models/custom` | Treinos e modelos importados |
| `models/default` | `/opt/sfaao/models/default` | Modelos padrão |
| `home` | `/home/sfaao` | Preferências e cache |

Exemplo do treino UTSig no Rocky Linux, para uma conta chamada `dioxfile`:

```text
/home/dioxfile/.local/share/SFAAO/runtime/models/custom/SFAAO_UTSig_resnet34_triplet/
```

O monitor mostra o caminho interno `/opt/sfaao/models/custom/SFAAO_UTSig_resnet34_triplet`. Para preservar a retomada, mantenha a pasta completa. O nome do diretório pode diferir do nome exibido no Gerenciador de Modelos.

## 8. Diagnóstico de primeira execução

| Situação | Verificação |
|---|---|
| A imagem carrega toda vez | Confira a conta, o runtime e o resultado de `podman info --format '{{.Store.GraphRoot}}'`. Execute `sfaao --prepare` novamente nessa mesma conta. |
| A interface não abre | Inicie `sfaao` no terminal da sessão gráfica e confira `DISPLAY`. Preserve a autenticação X11 e as proteções do SELinux. |
| A pasta existe, mas a base não aparece | Em **IA → Gerenciar Datasets**, confira o nome, perfil, caminho interno e disponibilidade. Use a interface para validar a base. |
| Download começa devagar | O primeiro treino com pesos pré-treinados pode precisar de internet. Confira o cache e a conectividade do contêiner com os dois domínios PyTorch. A revisão 3 dá preferência a IPv4 dentro do aplicativo Linux. |
| GPU indisponível | Confira o driver e a integração NVIDIA com o runtime. Para isolar o teste em CPU, execute `SFAAO_GPU_MODE=cpu sfaao` e escolha CPU no treino. |

O dispositivo efetivo deve ser conferido no registro do treino. Consulte [treinamento e retomada](TRAINING-PTBR.md), [licenciamento](LICENSING-PTBR.md) e [segurança](SECURITY-PTBR.md).

## 9. Remoção e recuperação

Feche o aplicativo e confira o backup. Para remover o programa, use o gerenciador de pacotes do sistema ou o desinstalador Windows. Trate o armazenamento persistente, os dados externos e as imagens locais como itens separados. A desinstalação do DEB preservou os dados da conta no teste. Verifique cada instalação antes de qualquer limpeza. Após restaurar, confira os vínculos do banco com os arquivos, a licença e o modelo ativo.

## 10. Conferência no equipamento de destino

Use a lista correspondente como ficha de teste local. Marque os itens apenas depois de verificar o equipamento.

### Checklist Windows


- [ ] pacote Windows final construído;
- [ ] nenhum `.py` proprietário em forma-fonte;
- [ ] runtime/dependências encapsulados;
- [ ] inicialização independente do ambiente de desenvolvimento;
- [ ] licença validada;
- [ ] fingerprint validado;
- [ ] secure time/TimeGuard validados;
- [ ] integrity check validado;
- [ ] SQLite validado;
- [ ] ADMIN/EXAMINER validados;
- [ ] ACLs finais validadas;
- [ ] datasets de terceiros ausentes;
- [ ] modelos de homologação ausentes;
- [ ] DOCX/PDF validados;
- [ ] treinamento validado;
- [ ] `SCIENTIFIC_EXTERNAL` validado;
- [ ] `FORENSIC_CASE` validado quando permitido;
- [ ] comparação validada;
- [ ] encerramento limpo validado;
- [ ] atualização/desinstalação validadas;
- [ ] hash final registrado.

---

### Checklist Linux


- [ ] pacote Linux final construído;
- [ ] nenhum `.py` proprietário em forma-fonte;
- [ ] runtime/dependências encapsulados;
- [ ] inicialização independente do ambiente de desenvolvimento;
- [ ] licença validada;
- [ ] fingerprint validado;
- [ ] secure time/TimeGuard validados;
- [ ] integrity check validado;
- [ ] SQLite validado;
- [ ] ADMIN/EXAMINER validados;
- [ ] permissões POSIX finais validadas;
- [ ] datasets de terceiros ausentes;
- [ ] modelos de homologação ausentes;
- [ ] DOCX/PDF validados;
- [ ] treinamento validado;
- [ ] `SCIENTIFIC_EXTERNAL` validado;
- [ ] `FORENSIC_CASE` validado quando permitido;
- [ ] comparação validada;
- [ ] encerramento limpo validado;
- [ ] atualização/remoção validadas;
- [ ] hash final registrado.

---
