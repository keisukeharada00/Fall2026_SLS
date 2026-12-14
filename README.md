# Final_Fall2026_SLS
NLP_corpus

## Introductions
This repository is for my corpus project (Automatic Classification of Inner- and Outer-Relationship Relative Clauses in L1 and L2 Japanese Writing Using Supervised Learning)

### Timeline
Fall2026-SLS775

#### (Code Overview)
[DescriptiveStats.ipynb]
This file calculates descriptive statistics for Japanese essay length, measured in characters excluding whitespace. I used the code to calculate the total number of essays, total character count, mean, standard deviation, median, minimum, and maximum. 
##### (How to run)
1. Open the file in Google Colab.
2. Create a folder named Data under /content/.
3. Upload the essay files (.txt) to /content/Data/, with one essay per file.
4. Select Runtime → Run all.
5. The results will be displayed and automatically downloaded as descriptive_statistics.png.

[FinalProject.ipynb]
This file contains the codes I used to classify inner-relationship (INRC) and outer-relationship (OUTRC) relative clauses in L1 and L2 Japanese essay writing. I used the same codes for both L1 and L2 analysis. The manually annotated sentences are divided into training (80%), development (10%), and test (10%) sets. Classification performance is evaluated using token accuracy, precision, recall, and F1 scores.
##### (How to run)
1. Open the file in Google Colab.
2. After running "from pathlib import Path", upload a manually annotated text file.
3. Select Runtime → Run all.
4. Download the classification report.


