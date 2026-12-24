# Training, transferring settings and resuming in SFAAO 2.4.1

**EN-US** · [Português](../PTBR/TRAINING-PTBR.md) · [Index](../README.md)

| Goal | Action under AI → Train Model | What you need |
|---|---|---|
| Start an experiment | **Start Training** | An available dataset and a new destination |
| Reuse a configuration | **Export SFAAO-HIPER** and **Import SFAAO-HIPER** | JSON file, local dataset and new destination |
| Continue an interrupted run | **Resume Training** | Original experiment folder with a valid checkpoint |

## 1. Prepare the computer

For long CPU or CUDA runs, connect the computer to AC power, provide adequate ventilation and check disk space. Allow room for one checkpoint per epoch and for the final artifacts. Use a short run to estimate actual storage requirements.

- **Windows 11.** Under Settings → System → Power & battery, set the plugged-in sleep timeout to **Never** for the run, subject to local policy. Alternatively, record the previous value and run `powercfg /change standby-timeout-ac 0` in an authorized administrator terminal. Check the active plan with `powercfg /query` and the available sleep states with `powercfg /a`. Consider Modern Standby if the computer supports it. Review the lid action, hibernation and, for USB storage, the device power management policy.
- **Linux.** In your desktop power settings, review automatic suspend on AC power, hibernation and the lid action. For a VM, check the host as well.
- **Both systems.** Keep the screen lock required by your organization. The display can turn off independently of computer sleep. Restore temporary settings after training. If the run appears to pause, compare training and system timestamps before attributing the delay to sleep.

## 2. Configure a new run

1. In **AI → Manage Datasets**, confirm registration and availability. On Linux, choose the folder visible inside the container. A synthetic GPDS dataset registered as `GPDS-Synthetic` can point to `/data/datasets/firmasSINTESISmanuscritas`.
2. Open **AI → Train Model**. Choose a dataset, mode, backbone, loss function, distance and device. Review the optimizer, learning rate, scheduler, sampling, seed, epochs and early stopping. See the [tutorial](TUTORIAL-ENG.md) for available settings.
3. If you select **Use pretrained weights**, prepare the cache before working offline. The first request may contact `download.pytorch.org` and follow a redirect to `download-r2.pytorch.org`. The download percentage shows the weight transfer. The monitor displays epoch results after processing starts.
4. Enter a valid model name. Click **Select Output Directory** and choose the **parent folder**. SFAAO appends the model name. Check the displayed path and let the application create the subfolder. If the folder exists or belongs to a registered model, choose another destination.
5. Click **Start Training**. Check the name, dataset, output path and first epoch in the monitor. Record the actual device and keep the run history.

## 3. Reuse a configuration with SFAAO-HIPER

On the source system, select the dataset, adjust the settings and click **Export SFAAO-HIPER**. Save the JSON file. The `SFAAO-HIPER` version `1.0` format contains the dataset name and profile and the training parameters. Images, weights and optimizer state remain outside the JSON file.

On the destination system, register the local dataset with the exact same case-sensitive name and matching profile. Click **Import SFAAO-HIPER**. Check the device and suggested output folder, particularly if a previous model is still registered. If the dataset is unregistered or unavailable, SFAAO blocks training. Check the registration and access to the local folder. Then import the profile again.

## 4. Cancel and resume across sessions

1. Wait for an epoch to finish and its checkpoint to be saved. Click **Cancel Training**, confirm and wait for the cancellation status. To test persistence, close SFAAO, reopen it and sign in.
2. In **AI → Train Model**, click **Resume Training**. Select the **experiment folder** containing `configs/` and `checkpoints/`.
3. Review the model, dataset, mode, checkpoint, next epoch, total epochs, best epoch, best EER and device. Confirm only if these details match the intended experiment.
4. Training resumes at the epoch following the last valid saved epoch. SFAAO restores hyperparameters from the checkpoint and saves the resume configuration under `configs/resume_epoch_…/`, preserving the original settings. The monitor displays the history of completed epochs.
5. On completion, check the output files and registration in the Model Manager. Check which model is active before comparing signatures.

**DEB 2.4.1-3 example.** A PAIR run using BHSig260-B and ResNet18 was canceled during epoch 4 of 4. After the application restarted, checkpoint 3 restored the history of epochs 1 through 3. Only epoch 4 ran in the new session. The final count was four epochs.

If the run cannot resume, check the original experiment path, `best_model.pth`, the dataset directory, the profile and the checkpoints. The application requires a valid epoch below the requested total. Preserve the originals and use only files from known sources.

## 5. Interpret completion

In `metrics/training_metrics.json`, check `epochs_requested`, `epochs_executed`, `best_epoch`, `best_eer`, `history` and `early_stopping`. Improvement requires a validation EER below the previous best EER minus `min_delta`. Once `min_epochs` has been reached, training can end when the count of epochs without improvement reaches `patience`.

Consider five requested epochs, a minimum of two and a patience of three. If epoch 1 had the best EER and the next three epochs did not improve enough, training can complete at epoch 4. Check the recorded counter. The best epoch can precede the last epoch.

Training EER describes model validation. Before applying the model to a case, follow the [calibration procedure for the selected protocol](CALIBRATION-ENG.md). Check [file locations](INSTALLATION-ENG.md) before exporting, moving or copying data.


![Resume confirmation. Epoch 3 was saved and epoch 4 is next. The best epoch may precede the checkpoint.](../MANUAL/ENG/figures/22_resume.png)

[Power and sleep references](REFERENCES-ENG.md)
