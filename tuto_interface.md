## Launch a training

* In the settings panel, click on the "Add" button located in the "CORPUS LIST" group and select a corpus file in the dialog box. 
The default directory for Corpus is : /data/input/Corpus.

The corpus uses a (P A O R, P A O R) coding (Predicate Action Object Receiver). Corpus must follow precisely the syntax below.

> Example :

> `<train data>`

> `V1 N1 N2 <o> [A-P-O-_-_-_-_-_-_][_-_-_-_-_-_-_-_-_] <o>; the N1 V1 the N2`

> `V1 N1 N2 , V2 N2 N4 N5 <o> [A-P-O-_-_-_-_-_-_][_-_-A-P-O-R-_-_-_] <o>; the N1 V1 the N2 that V2 the N4 to the N5`

> `...`

> `</train data>`

> `<test data>`

> `V1 N1 N2 <o> [O-P-A-_-_-_-_-_-_][_-_-_-_-_-_-_-_-_] <o>`

> `</test data>`
***

* Now click on the "Set" button located in the "CORPUS SETTINGS" group and select a settings file in the dialog box. 

The default directory for Settings is : /data/input/Settings.

The first line of the settings files lists the CCW (Closed Class Words) and the second defines the structure to be used. 
The CCW and the structure items must be separated by one blank.

> Example :

> and s of the to . -ed -ing -s by it that was did , from

> P0 A1 O2 R3

The digit associated to the letter in the structure is the index.

* Now pay attetion to the differents parameters in the "RESERVOIR PARAMETERS" group. The number of neurons is the critical parameters and may differ greatly according to the corpus size. 

> Example : 

> `- 10 sentences -> 500 Neurons`

> `- 50 sentences -> 2000 Neurons`

> `- 120 sentences -> 5000 Neurons`

> `- 300 sentences -> 10000 Neurons`

> `- 460 sentences -> 18000 Neurons`
