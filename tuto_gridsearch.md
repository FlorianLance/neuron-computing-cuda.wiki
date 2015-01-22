### Description of the interface :

* **Uses only the start value** -> Only the values defined in the **Start value** column will be used, no operation wil be applied on theses values.

* **Enable** -> if unchecked the value defined int **Start value** will not be used, instead a default value will be defined.

* **Start value / End value / Operation** columns -> Create a parameter list to be used, it starts with the value defined in **Start value** and apply each time the operation defined in **Operation** to it up to the value defined in **End value**

Example : Column  : **Neurons number**  / **Start value** : 500 / **End value** : 2000 / **Operation** : +500 -> parameter list : (500 - 1000 - 1500 - 2000) Theses 4 values will be used in the grid search for the **Neurons number** parameter.

* **Operation** : operators accepted :  **+ * - /**, if the end value cannot be reached, the parameter list will be invalid and the current value will be displayed in red.

* Each parameter has a default value if it is not enabled, but the **Sparcity** default value parameter depends of the **Neurons number** value -> **Sparcity** = 10 / **Neurons number**

* **Nb of Use** -> Number of times each value of the parameter list will be used.

### User case : 

![Parameters](http://i.imgur.com/jN8MgqW.png?1 "Parameters")

* **Neurons number** : (500 - 750 - 1000)  -> 3 
* **Leak rate**      : (0.20 - 0.25 - 0.30 - 0.35 - 0.40 - 0.45 - 0.50) -> 7
* **Input scaling**  : (0.20 0.20 0.20) -> 3
* **Spectral radius** : (default value) -> 1
* **Ridge** : (default value) -> 1
* **Sparcity** : (default value) -> 1
* Total number : 3 * 7 * 3 * 1 * 1 * 1 = 63

63 training will be done successively with theses parameters.

