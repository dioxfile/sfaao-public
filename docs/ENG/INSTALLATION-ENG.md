# Installing and updating SFAAO 2.4.1

**EN-US** · [Português](../PTBR/INSTALLATION-PTBR.md) · [Index](../README.md)

## 1. Choose an installer

Choose **one** installer for your operating system. All three support CPU and CUDA. Hardware testing on Windows used an NVIDIA GeForce RTX 5070. Linux tests for this release used the CPU. Linux validation on an NVIDIA GPU is still pending.

| Package | Bytes | SHA-256 |
|---|---:|---|
| `01_DEB/sfaao_2.4.1-3_amd64.deb` | 3371114832 | `53a8df81addb0474b946e2644d1c47695424244361d9c868039877f7e96a6124` |
| `02_RPM/sfaao-2.4.1-3.x86_64.rpm` | 3371120784 | `64e77f107f6bac982836bde3e8b354de9cb24c7d00a51590d22c6dbe283a1325` |
| `03_WINDOWS/SFAAO_Setup_2.4.1_Windows_CPU_CUDA.exe` | 1848693570 | `3dcca0fa42c88deede9b7871816f0c50342f2959b6b8ac447567a67f31ef0906` |

SHA-256 · `06_CHECKSUMS/SHA256SUMS.txt`

`9f090c7b60bf26d9843d094fdcaaa826021513191d9143ffe11badd951287e85`

Run the commands below from `SFAAO_DISTRIBUTION_2.4.1_FINAL`. The Linux packages include a local OCI image. Allow space for the package, the installed TAR, the image loaded into the user account and the working data. The TAR alone is 6,666,658,304 bytes. Check both `/` and `/home` with `df -h / "$HOME"`.

## 2. Check the files

Compare the installer SHA-256 digest with a reference obtained through a trusted channel. If it differs, stop and request an intact copy. A hash identifies file contents. Authenticity depends on how you obtained the reference.

**Linux** · To check the entire distribution, run both commands and check all three results.

```bash
sha256sum 06_CHECKSUMS/SHA256SUMS.txt
sha256sum -c 06_CHECKSUMS/SHA256SUMS.txt
```

**Windows** · In PowerShell, compare the Hash field with the EXE reference value.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\03_WINDOWS\SFAAO_Setup_2.4.1_Windows_CPU_CUDA.exe'
```

## 3. Preserve your data during an update

Complete or cancel training and close the application. Check the latest saved checkpoint. Make a consistent backup of operational storage, including the database and SQLite companion files, cases, models, calibrations, reports, metadata and license. Include external project data. Check that the backup can be restored. Apply the same access controls as for the originals.

Install over the previous version when compatible. Linux upgrade tests covered 2.4.1-2 to 2.4.1-3. Avoid cleanup scripts from earlier releases. After upgrading, confirm the language, license, user account, available datasets and active model before working on cases.

## 4. Windows 11

1. Run the verified EXE. Follow the installer and use the installed shortcut.
2. If activation is required, use the Windows license request and installation utilities on the target computer. Send only the generated request to the authorized issuer. Install the license returned for that computer.
3. Create the initial administrator on a system without users. Otherwise, sign in to your existing account.
4. To use CUDA, check that the GPU is available to the runtime and verify the device recorded for the training run.

The Windows utilities are `sfaao-license-request.cmd` and `sfaao-license-install.cmd`. Check persistent data under `C:\ProgramData\SFAAO`.

## 5. Linux Mint, Debian and Rocky Linux

Use a graphical session with X11 available and a container runtime configured for your account. The tested workflow used rootless Podman. The launcher also supports Docker. Before using Podman, run `podman info` under the account that will launch the application.

Choose the command for your distribution.

**DEB package · amd64**

```bash
sudo apt install ./01_DEB/sfaao_2.4.1-3_amd64.deb
```

**RPM package · x86_64**

```bash
sudo dnf install ./02_RPM/sfaao-2.4.1-3.x86_64.rpm
```

Run client commands **without sudo**. The optional full verification reads the entire TAR. Preparation loads the local image in advance and can take several minutes on first use.

```bash
sfaao --verify
sfaao --prepare
```

Expect `SFAAO_PACKAGE_VERIFY_OK` and `SFAAO_IMAGE_PREPARED_OK`. With the same storage and image ID, subsequent launches reuse the image. Importing the local TAR and downloading pretrained backbone weights are separate operations.

## 6. Activate and launch on Linux

If a valid license is already installed for this environment, run `sfaao`. If you need a license, generate the request on the target machine.

```bash
sfaao-license-request "$HOME/SFAAO_LICENSE_REQUEST.json"
```

Send only this JSON file to the authorized issuer. Once you receive your license, replace the example filename with the actual filename. The licensing tools can also prepare the local image.

```bash
sfaao-license-install "$HOME/Downloads/license.sfaao"
sfaao
```

Linux may reject a Windows license on the same computer. Generate the request on the operating system that will run the application. Signing in is a separate step.

## 7. Locate your data on Linux

The default root is `~/.local/share/SFAAO/runtime/`. If set, `XDG_DATA_HOME` replaces `~/.local/share`. Changing it can also switch the Podman storage location. Check `readlink -f "$HOME/SFAAO_Data"` before copying files. An existing shortcut may point to another installation.

| Folder under the runtime root | Container | Purpose |
|---|---|---|
| `storage` | `/opt/sfaao/storage` | Database, license and cases |
| `security_state` | `/opt/sfaao/security/state` | Security state |
| `data/datasets` | `/data/datasets` | Datasets |
| `data/images` | `/data/images` | Input images |
| `data/models` | `/data/models` | Model packages to import |
| `models/custom` | `/opt/sfaao/models/custom` | Training runs and imported models |
| `models/default` | `/opt/sfaao/models/default` | Default models |
| `home` | `/home/sfaao` | Settings and cache |

Example from the UTSig training run on Rocky Linux under the account `dioxfile`:

```text
/home/dioxfile/.local/share/SFAAO/runtime/models/custom/SFAAO_UTSig_resnet34_triplet/
```

The monitor shows the internal path `/opt/sfaao/models/custom/SFAAO_UTSig_resnet34_triplet`. Keep the entire folder to preserve resume capability. The directory name can differ from the name displayed in the Model Manager.

## 8. Troubleshoot startup

| Symptom | What to check |
|---|---|
| The image loads on every launch | Check the account, runtime and output of `podman info --format '{{.Store.GraphRoot}}'`. Run `sfaao --prepare` under the same account. |
| The interface does not open | Run `sfaao` in the graphical session terminal and check `DISPLAY`. Keep X11 authentication and SELinux protections in place. |
| A dataset folder exists but the dataset is missing | In **AI → Manage Datasets**, check the name, profile, internal path and availability. Validate the dataset in the interface. |
| A download takes time to start | The first training run with pretrained weights may need internet access. Check the cache and connectivity to both PyTorch domains from inside the container. Revision 3 prefers IPv4 inside the Linux application. |
| GPU unavailable | Check the driver and NVIDIA runtime integration. To isolate a CPU test, run `SFAAO_GPU_MODE=cpu sfaao` and select CPU for training. |

Check the device actually recorded for the run. See [training and resuming](TRAINING-ENG.md), [licensing](LICENSING-ENG.md) and [security](SECURITY-ENG.md).

## 9. Removal and recovery

Close SFAAO and verify the backup. Use your system package manager or Windows uninstaller to remove the program. Treat persistent data, external files and local images as separate items. In testing, removing the DEB preserved account data. Inspect each installation before cleanup. After restoration, verify database links to files, the license and the active model.

## 10. Verification on the target machine

Use the relevant checklist as a local test record. Check items only after verifying the target machine.

### Windows checklist


- [ ] final Windows package built;
- [ ] no proprietary `.py` source files distributed;
- [ ] runtime/dependencies encapsulated;
- [ ] startup independent of development environment;
- [ ] license validated;
- [ ] fingerprint validated;
- [ ] secure time/TimeGuard validated;
- [ ] integrity check validated;
- [ ] SQLite validated;
- [ ] ADMIN/EXAMINER validated;
- [ ] final ACLs validated;
- [ ] third-party datasets absent;
- [ ] homologation models absent;
- [ ] DOCX/PDF validated;
- [ ] training validated;
- [ ] `SCIENTIFIC_EXTERNAL` validated;
- [ ] `FORENSIC_CASE` validated when allowed;
- [ ] comparison validated;
- [ ] clean shutdown validated;
- [ ] update/uninstall validated;
- [ ] final hash recorded.

---

### Linux checklist


- [ ] final Linux package built;
- [ ] no proprietary `.py` source files distributed;
- [ ] runtime/dependencies encapsulated;
- [ ] startup independent of development environment;
- [ ] license validated;
- [ ] fingerprint validated;
- [ ] secure time/TimeGuard validated;
- [ ] integrity check validated;
- [ ] SQLite validated;
- [ ] ADMIN/EXAMINER validated;
- [ ] final POSIX permissions validated;
- [ ] third-party datasets absent;
- [ ] homologation models absent;
- [ ] DOCX/PDF validated;
- [ ] training validated;
- [ ] `SCIENTIFIC_EXTERNAL` validated;
- [ ] `FORENSIC_CASE` validated when allowed;
- [ ] comparison validated;
- [ ] clean shutdown validated;
- [ ] update/removal validated;
- [ ] final hash recorded.

---
