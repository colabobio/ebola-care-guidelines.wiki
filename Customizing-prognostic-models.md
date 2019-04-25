The models used by the app are stored inside the [app/src/main/assets/models](https://github.com/broadinstitute/ebola-care-guidelines/tree/master/app/src/main/assets/models) folder in the app's source. This folder contains the list.txt file with the models to load into the app, one per line, sorted from highest to lowest priority. This means that the first model the list will be tried fist to compute the severity score of the patient, in case the data is not enough, the second model will be tried, and so on:

```
parsimonious
parsimonious-notemp
ws-parsimonious
ws-parsimonious-notemp
ws-minimal
minimal
clinical-only
ws-clinical-only
```

## Predictor variables

Alongside the list.txt file, there is a variables.txt file that contains the list of all the predictor variables, their names, types, and some additional parameters. This file should contains all the variables used by all the models listed in list.txt. The following is a shortened example of a variables.txt file:

```
PatientAge INT
PatientSex BINARY {0:female,1:male}
Fever:1 BINARY
Bleeding:1 BINARY
FeverTemperature FLOAT
cycletime EQUATION (cycletime-CycletimeMean)/CycletimeSTD
CycletimeMean FLOAT DEF:25
CycletimeSTD FLOAT DEF:5
```
Variables have a name, which is the first word in each line. Variables can be grouped (for example, all sign/symptoms begin inside a tab in the data-entry form), and the group can be indicated by a semicolon followed by the group number, as it is the case with Fever and Bleeding, which both belong to group 1.

The variable type comes next (INT, FLOAT, BINARY, and EQUATION). The interpretation of INT and FLOAT is straightforward and simply indicates numerical variables that can accept integer or decimal point values. The BINARY type is reserved for categorical variables that can only take two values, 0 or 1. Some binary variables, like PatientSex, also include a "dictionary" that maps the 0,1 values to the labels that should be shown un the app's UI. Again, in this case, the value 0 is mapped to female and 1 to male.

Finally, EQUATION variables are variables whole is calculated using the equation provided at the end of the line. This allows to do things like normalizing the value of a variable, like it is the case of cycletime. The equation ```(cycletime-CycletimeMean)/CycletimeSTD``` means that the value of the CycletimeMean will be subtracted from the user-entered value of cycletime, and the resulting difference will be divided by CycletimeSTD. Those "auxiliary" variables, in turn, have default values, here 25 and 5, so they don't need to be entered every time by the user.

Finally, the variable names in this file may not be clear to the users of the app. Therefore, it is possible to map them to nicely formatted names, even in different language, by entering each corresponding variable and its screen label in the [strings.xml](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/app/src/main/res/values/strings.xml#L343) file in the app's resources folder:

```
<string name="PatientAge">"Age"</string>
<string name="PatientSex">"Sex"</string>
<string name="Fever">"Fever"</string>
<string name="Bleeding">"Bleeding"</string>
<string name="FeverTemperature">"Temp"</string>
<string name="cycletime">"Cycle Threshold"</string>
<string name="CycletimeMean">"CT mean"</string>
<string name="CycletimeSTD">"CT standard deviation"</string>
```

If the app includes translations of the UI in other languages, this user-friendly names should be provided in those languages as well.

## Model specification and ranges

Each model name should match a subfolder inside the models folder. Each model subfolder, in turn, should contain two files, model.csv and ranges.txt. The csv file holds the model specification: predictor variables,  coefficients and types of each term, and additional parameters such as the knots in the [restricted cubic splines](https://pdfs.semanticscholar.org/46d2/ffb174fe4b3e3091f3c24780f843877dfb7f.pdf) (RCS) terms. For example, follow [this link](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/app/src/main/assets/models/parsimonious/model.csv) to open the specification file of the parsimonious model included with the app. The guidelines app currently supports logistic regression models regular linear terms and interaction and RCS as non-linear terms. In the specifications file they are defined as follows:

```
"Intercept",8.14656177705626,"linear","none"
"cycletime",-0.691965112582966,"linear","none"
"PatientAge",-0.0588981134983225,"RCS0","none"
"PatientAge'",0.103257708293406,"RCS1","5 30 58"
 "cycletime * reftime",-0.0420557816646681,"product","none"
```

In this sample, the first line contains intercept of the logit model (the constant term), followed by a regular linear term for the cycltime variable that provides the coefficient c=-0.691965112582966 (so the term is c * cycletime). The next two lines contain the two parts of an RCS term, a linear term and the actual spline function with the corresponding knots. In this case, these two lines become evaluated as:

```
f(X) = C0 X + C1 [ max(X - k1, 0)^3 - max(X - k2, 0)^3 (k3 - k1)/(k3 - k2) + max(X - k3) (k2 - k1)/(k2 - k1) ] / (k3 - k1)^2
```

where X = PatientAge, C0 = -0.058898113498322, C1 = 0.103257708293406, k1 = 5, k2 = 30, k=58.

The last line is the example is an interaction term of the form C cycletime x reftime, with C = -0.0420557816646681. All the logic that loads these models and evaluates them on the data is in the [LogRegModel class](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/app/src/main/java/org/broadinstitute/ebola_care_guidelines/LogRegModel.java).

The [ranges.txt](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/app/src/main/assets/models/parsimonious/ranges.txt) file contains the minimum and maximum value of each term calculated over the training set. These ranges are used by the app to generate the severity visualizations, where the user can see the total range of contributions of each term to the total score.

Adding a new model to the app simply involves inserting the name into the list file, and then copying the model.csv and ranges.txt files into the corresponding model subfolder. The models included here were generated with the following [Jupyter notebook](https://github.com/broadinstitute/ebola-imc-code/blob/master/models/1%20-%20Model%20Generation.ipynb).

