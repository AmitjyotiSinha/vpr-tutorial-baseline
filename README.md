# vpr-tutorial-baseline
This notebook runs the tutorial's VPR demo and adds a failure analysis: which query images are matched incorrectly, how far down the ranking the correct match appears, and what the most confident wrong matches look like. It is built on top of the VPR Tutorial by stschubert.

# Setup
Dataset: GardensPoint Walking (day_right vs night_right, 200 images per set)
Descriptor: HDC-DELF (holistic descriptor)
Platform: Google Colab
Results
Metric	Value
R@1	0.420
R@5	0.870
R@10	0.925

The correct place is usually found within the top 5, but it is often not ranked first. Day-to-night appearance change is a hard case for a lightweight descriptor like HDC-DELF.

# Failure Analysis

The analysis (last two cells of the notebook) does the following:

Counts failures at R@1 and reports where the correct match actually ranks (rank 2-5, rank 6-10, beyond 10).
Plots a histogram of top-1 similarity scores for correct vs. wrong matches.
Shows the most confident wrong matches side by side: the query, the wrongly retrieved image, and the correct image.

# Fixes Needed to Run the Tutorial on Current Colab

The original notebook needed a few changes to run on current library versions:

1. Clone the repo first so the evaluation, matching and datasets modules are found:
   
'''python
!git clone
https://github.com/stschubert/VPR_Tutorial.git
%cd VPR_Tutorial
'''

2. Install the missing package:

'''python
!pip install tensorflow_hub
'''

3. NumPy 2.x compatibility:
   - 'np.trapz' was renamed to np.trapezoid.
   - 'int(array_element)' fails on 1-element arrays, so '.item()' was added in 'evaluation/show_correct_and_wrong_matches.py'.
# How to Run
Open demo.ipynb in Google Colab.
Run the setup cells above.
Run all cells in order, then the failure analysis cells at the end.

# Credits

Based on the VPR Tutorial by Stefan Schubert et al.: https://github.com/stschubert/VPR_Tutorial
