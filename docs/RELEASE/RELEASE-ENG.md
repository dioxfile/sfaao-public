# SFAAO 2.4.1 · Release notes

**Windows K09 and Linux revision 3** · December 23, 2026

## Changes for users

- Select Brazilian Portuguese or US English at first use, at sign-in or in the main window. Restart the application to apply the change.
- Use SFAAO-HIPER to transfer settings in JSON. Register the dataset on the destination machine first. To continue the same experiment, choose its original folder under **Resume Training**.
- Output validation checks for existing destinations. Linux accepts absolute POSIX paths. AI Model Manager distinguishes registration from activation.
- Registration and history timestamps use local time. RC and RO plots indicate the observed rates at the EER operating point. Compatible historical packages can produce temporary views in the selected language.
- On Linux, licensing or `sfaao --prepare` can prepare the image. Run `sfaao --verify` for a full audit. Revision 3 prefers IPv4 inside the container. Pretrained weights missing from the cache may still require network access.

## Test coverage

Windows 11 tests included CPU and an NVIDIA GeForce RTX 5070. CPU tests across Linux Mint, Debian and Rocky Linux covered installation, licensing, the graphical interface, persistent data, training and forensic operations. The revision 3 resume test on Debian restored three BHSig260-B epochs and completed the fourth. Rocky tests using the C08FIX1 image included the forensic and scientific protocols.

The Linux packages include CUDA 13.0 support. Validation on physical NVIDIA GPU hardware under Linux is still pending. Software tests do not establish biometric performance on new data.

[Installation, paths and hashes](../ENG/INSTALLATION-ENG.md) · [Training](../ENG/TRAINING-ENG.md) · [Manual](../MANUAL/ENG/SFAAO_MANUAL_2.4.1_FINAL_ENG.pdf)
