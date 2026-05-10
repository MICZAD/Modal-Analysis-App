# Modal-Analysis-App
App that detects the modal angular frequencies and mode shape factors of multi-modal buildings and bridges

FILE FUNCTIONALITY IN MODAL ANALYSIS SOFTWARE

The Modal Analysis Software has the following file functionality in terms of a text file.

Create
Load
Save
Print

The app allows the end user to create a storage file in text using the project name, it also allows the end user to save the output in terms of the storey masses, stiffnesses, modal frequencies and mode shape factors. After these data have been saved and closed, they can be opened up later with the Load button by selecting the project to open and then, clicking on load under file. The output can also be printed out on opening it with the exception of the mode shape factors which must be copied and placed in a spreadsheet before printing. In saving the data, a directory is first created, Ie, C:\Desktop\Modal Analysis Projects. From there, the project name is created as a folder with the project textfile contained within it.
The file functionality contained within the app makes the management of data very convenient.



TROUBLE SHOOTING INCOMPLETE ANALYSIS

The Modal Analysis Software by default assigns a value equal to the number of storys to the increment magnitude used in the analysis. In the event that the analysis is completed and no modal frequencies are detected, it only means that the increment magnitude was greater than the spacing of the frequencies. To resolve this problem, key in half of the increment magnitude as an integer and run the analysis again. In keying in half of the increment magnitude, round it off to the nearest integer before use in the analysis. This should resolve the problem and at times, even speed up the time for analysis.
