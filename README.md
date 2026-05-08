# Modal-Analysis-App
App that detects the modal angular frequencies and mode shape factors of multi-modal buildings and bridges

TROUBLE SHOOTING INCOMPLETE ANALYSIS

The Modal Analysis Software by default assigns a value equal to the number of storys to the increment magnitude used in the analysis. In the event that the analysis is completed and no modal frequencies are detected, it only means that the increment magnitude was greater than the spacing of the frequencies. To resolve this problem, key in half of the increment magnitude as an integer and run the analysis again. In keying in half of the increment magnitude, round it off to the nearest integer before use in the analysis. This should resolve the problem and at times, even speed up the time for analysis.
