The integration between the Ebola Care Guidelines app and CommCare is enabled by the [CommCare Support Library](https://github.com/dimagi/commcare-support-library). This library allows other Android apps to use CommCare as a form entry engine or as a data backend.

## Building the CommCare data-entry app

The CommCare app to be used by the guidelines app as the form entry engine has to collect the variables needed by the prognostic models. The list of those variables is stored in the [variables.txt](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/app/src/main/assets/models/variables.txt) file in the app's source. 

A new ComCare app compatible with the guidelines app can be created using in the CommCareHQ project space using the XForms provided [in this repo](https://github.com/broadinstitute/ebola-care-guidelines/tree/master/commcare). The app has to be created as a "Case List" so it can track both the patient registration with all the triage information needed by the guidelines app, as well as the follow up with the clinical outcome of the patient. The two XForms are then [registration](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/commcare/Register%20patient.xml) and [follow-up](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/commcare/Follow-up%20patient.xml). These forms can be updated into a new app to automatically import all the registration and follow-up questionnaires:

<img src="https://github.com/broadinstitute/ebola-care-guidelines/blob/master/images/commcare-registration-import.png" width="900"/>

<img src="https://github.com/broadinstitute/ebola-care-guidelines/blob/master/images/commcare-follow-up-import.png" width="900"/>

However, the questions in the registration form such as age in years, sex, pregnancy status, etc. need to be linked to case properties, whose names should match the variables they represent in the models. This is done by managing the case:

<img src="https://github.com/broadinstitute/ebola-care-guidelines/blob/master/images/commcare-case-management.png" width="900"/>

There is no need to do this for the choice values for the signs/symptoms, such as fever, headache, as for those the associated variable names can be directly set in the "Choice Value" field:

<img src="https://github.com/broadinstitute/ebola-care-guidelines/blob/master/images/commcare-choice-value.png" width="900"/>

## Accessing CommCare data from the guidelines app

The logic of the CommCare integration works as follows: first, [ask the user](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/app/src/main/java/org/broadinstitute/ebola_care_guidelines/CommCareEntryDialog.java#L21) to create new case or lookup existing case. If the user choses to create a new case, the guidelines app will [open the CommCare app](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/app/src/main/java/org/broadinstitute/ebola_care_guidelines/CommCareEntryDialog.java#L32) to go through the data entry forms. On the other hand, if the users wants to load an existing case into the app, he or she will first have [to browse](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/app/src/main/java/org/broadinstitute/ebola_care_guidelines/CaseSelectorActivity.java#L31) the existing cases and then [load the actual data](https://github.com/broadinstitute/ebola-care-guidelines/blob/master/app/src/main/java/org/broadinstitute/ebola_care_guidelines/CaseSelectorActivity.java#L51) from the selected case.






