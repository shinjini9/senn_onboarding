# SENN Task 2: Memory Wrap

## 1. What I Did

For this task, I reproduced the Memory Wrap project from the KRLGroup GitHub repository. I used the pretrained model and SVHN dataset to generate visual explanations and then looked at 10 randomly selected figures.

## 2. Setup

- Platform: Google Colab
- Model: MobileNet
- Dataset: SVHN
- Checkpoint: 2000.pt
- PyTorch: 2.14.1+cu130 (current environment)
- GPU: NVIDIA Tesla T4 (current runtime)

I downloaded the SVHN dataset and checked that both files passed the MD5 verification.

## 3. Generating the Figures

I ran the original generate_memory_images.py script using the 2000.pt checkpoint.

- Total figures generated: 8,678
- Time taken: 249.76 minutes
- Script return code: 0

All 8,678 figures were successfully generated and backed up to Google Drive.

## 4. Selected Figures and Results

I used random.seed(2026) to select 10 figures to look at more closely.

| Figure | Actual labels | Predicted labels | Correct |
|---|---|---|---|
| 5855 | [3, 6, 2] | [3, 4, 2] | 2/3 |
| 15704 | [2, 3, 6] | [2, 2, 6] | 2/3 |
| 24701 | [3, 4, 5] | [3, 4, 5] | 3/3 |
| 25157 | [9, 2, 8] | [9, 2, 9] | 2/3 |
| 5045 | [6, 6, 5] | [6, 6, 5] | 3/3 |
| 10976 | [2, 2, 2] | [2, 2, 2] | 3/3 |
| 20675 | [2, 7, 5] | [2, 7, 6] | 2/3 |
| 24128 | [6, 2, 6] | [6, 2, 6] | 3/3 |
| 21680 | [6, 3, 5] | [6, 8, 4] | 1/3 |
| 11795 | [5, 4, 4] | [5, 4, 3] | 2/3 |

Out of the 30 predictions, 23 were correct, giving a sample accuracy of 76.67%.

This is only based on the 10 selected figures, not the model's overall accuracy.

## 5. What I Noticed

Some figures had all three predictions correct, while others had more mistakes. For example, figure 10976 had all three predictions correct, but figure 21680 only had one correct prediction.

## 6. Limitations

- I only looked closely at 10 selected figures.
- I visually checked the predicted labels in the figures.
- The 76.67% accuracy is only for my selected sample.
- I used an existing pretrained checkpoint instead of training the model myself.

## 7. Files

- generated_figures/: all 8,678 generated figures
- selected_explanations/: my 10 selected figures
- SETUP.md: notes about my setup and results
