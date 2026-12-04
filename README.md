# Audio-Text Recognition of the Pragmatic Function of Lexically Identical Short Responses in Conversation

Final project for *Artificial Intelligence and Deep Learning* (Dr. Deepak Rai), Ph.D. in Systems and Computer Engineering, Universidad Nacional Mayor de San Marcos. Author: Sergio Elvis Calizaya Milla.

## Research question

Short responses such as *yeah*, *right* and *okay* are written the same whether the listener signals attention, acknowledgement, agreement, a check question or a bid for the floor. Given the audio of a short response and its three preceding utterances in a meeting, does adding a self-supervised speech encoder (WavLM) to a text-and-context model (BERT) improve the recognition of its pragmatic function?

## Main result

Test set of ICSI-MRDA (2,518 responses from 12 unseen meetings), mean and standard deviation over seeds 1, 2 and 3.

| Model | Macro-F1 | UAR | Accuracy |
|---|---|---|---|
| Most frequent function per word | 0.268 | 0.299 | 0.520 |
| Majority class (continuer) | 0.124 | 0.200 | 0.450 |
| BERT, word and three preceding utterances (baseline) | 0.463 ± 0.012 | 0.517 ± 0.008 | 0.494 ± 0.024 |
| BERT + fine-tuned WavLM (proposed) | **0.535 ± 0.008** | **0.578 ± 0.011** | **0.553 ± 0.015** |

A paired bootstrap that resamples whole test meetings (2,000 replicates) places the gain above zero for every seed (+0.065, +0.091 and +0.059).

## Contents

| File | Description |
|---|---|
| `mrda_respuestas_cortas_final.ipynb` | The whole study in one notebook, already executed with all its outputs (data, training logs, tables and figures) |
| `results/RESUMEN.md` | All result tables written by the notebook |
| `results/resumen.csv` | One row per model and seed, with test metrics, best epoch and training time |
| `results/matrices_confusion.png` | Normalised confusion matrices of both models |
| `results/<model>_s<seed>/` | For each of the six runs, `metricas.json` (configuration, training history, validation and test metrics) and `predicciones_test.csv` (prediction and class probabilities for every test response). `texto` is the baseline and `fusion_ft` the proposed model |
| `requirements.txt` | Library versions of the reported run |

The notebook and the result files are written in Spanish. Its sections are 0 configuration, 1 environment, 2 data, 3 untrained references, 4 baseline, 5 proposed model, 6 evaluation and 7 export.

## How to reproduce

1. Upload `mrda_respuestas_cortas_final.ipynb` to Google Drive and open it with Google Colaboratory.
2. Select *Runtime -> Change runtime type -> T4 GPU*.
3. Select *Runtime -> Run all* and authorise access to Google Drive.

The notebook installs the pinned libraries, downloads the MRDA annotations, the ICSI audio and the pretrained models, builds the dataset, trains both models with three seeds and writes the results to `MyDrive/mrda_corrida_final/`. The reported run took about 1 h 45 min on an NVIDIA T4. Each step first checks whether its output already exists in Drive, so an interrupted session can be resumed with *Run all*.

GPU training is not fully deterministic, so a new run gives slightly different decimals. Four executions of the same design gave mean gains between 0.072 and 0.076 macro-F1.

## Data

- **Annotations.** MRDA corpus (Shriberg et al., 2004), downloaded from https://github.com/NathanDuran/MRDA-Corpus.
- **Audio.** ICSI Meeting Corpus (Janin et al., 2003), headset mix, downloaded from the server of the University of Edinburgh. Licence CC BY 4.0.
- **Subset.** 16,421 one-word responses (*yeah*, *right*, *okay*, *yes*, *yep*, *sure*) from 51 speakers, five functions (continuer, acknowledge, accept, check, floor), official meeting split of 51 / 12 / 12 meetings (11,261 / 2,642 / 2,518 responses).

The audio server was unreachable at least in mid-October 2026. If it fails, the prepared dataset (`datos.tar`, about 270 MB, with the CSV and the 16,421 clips) can be placed in `MyDrive/mrda_corrida_final/datos/` and the notebook will reuse it.

## References

- Janin, A., et al. (2003). The ICSI Meeting Corpus. *Proceedings of ICASSP 2003*.
- Shriberg, E., Dhillon, R., Bhagat, S., Ang, J., & Carvey, H. (2004). The ICSI Meeting Recorder Dialog Act (MRDA) Corpus. *Proceedings of SIGdial 2004*, 97-100.
- Devlin, J., Chang, M.-W., Lee, K., & Toutanova, K. (2019). BERT: Pre-training of deep bidirectional transformers for language understanding. *Proceedings of NAACL-HLT 2019*, 4171-4186.
- Chen, S., et al. (2022). WavLM: Large-scale self-supervised pre-training for full stack speech processing. *IEEE Journal of Selected Topics in Signal Processing, 16*(6), 1505-1518.

## Licence

Code under the MIT License (see `LICENSE`). The ICSI audio and the MRDA annotations keep their own CC BY 4.0 licence.
