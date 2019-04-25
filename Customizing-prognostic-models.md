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

Each model name should match a subfolder inside the models folder. Each model subfolder, in turn, should contain two files, model.csv and ranges.txt. The csv file holds the model specification: predictor variables,  coefficients and types of each term, and additional parameters such as the knots in the RCS (restricted cubic splines) terms. For example, follow [this link](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/app/src/main/assets/models/parsimonious/model.csv) to open the specification file of the parsimonious model included with the app.

The [ranges.txt](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/app/src/main/assets/models/parsimonious/ranges.txt) file contains the minimum and maximum value of each term calculated over the training set. These ranges are used by the app to generate the severity visualizations, where the user can see the total range of contributions of each term to the total score.

Adding a new model to the app simply involves inserting the name into the list file, and then copying the model.csv and ranges.txt files into the corresponding model subfolder. The models included here were generated with the following [Jupyter notebook](https://github.com/broadinstitute/ebola-imc-code/blob/master/models/1%20-%20Model%20Generation.ipynb).

