# Description
This page will explain you how to add a new subsidie in the Subsidie module of loket. This subsidie will appear in the list of `Beschikbare Subsidiemaatregelen` in de subsidie module. 

![image](https://user-images.githubusercontent.com/52280338/168996753-b5568c22-a966-44a8-ba3e-e66b716d53da.png)

## Relevant services
- [subsidie-application-management-service](https://github.com/lblod/subsidy-applications-management-service)
- [subsidy-application-flow-management-service](https://github.com/lblod/subsidy-application-flow-management-service)
## Relevant addons
- [ember-submission-form-fields](https://github.com/lblod/ember-submission-form-fields)

## Subsidie Structure
![subsidie-structure](https://user-images.githubusercontent.com/52280338/169005612-7b688efc-4e2a-4f39-8f00-690616c84b3a.png)

A subsidie form can exist of multiple steps (orange). In the app these steps are visible on the left side of a subsidie form. A form always requires at least one step. if we zoom in on a step we will see that it can have multiple versions (green). In theory you should never edit an existing step that has already been deployed (some exceptions apply e.g. typo's). So whenever you want to create a new field or make rather big changes to an already existing step, you then would create a new version for it. Each version then has a form.json & form.ttl file where the actual structure of the form is defined.

## Guide
We will be creating a simple form called `Practice` that has 1 subsidie step `Proposal` and 1 version for that step. We will keep the form simple. The user will be able to enter its contact details and banking information.

## Creating a new form

Let open app-digitaal-loket repo and create the nescessary folder and files for our new Practice subsidie. Subsidie forms are created under `/config/subsidie-application-management/forms/`. You should normally already see a couple of folders inside there. This is where our new subsidie form will exist.

![image](https://user-images.githubusercontent.com/52280338/168999457-13a9809d-47d4-4abc-b3cf-abc8f78b3546.png)

Form folder template
`/config/subsidie-application-management-service/forms/${FORM-NAME}/${STEP-NAME}/versions/${VERSION-DATE}/`

Lets create the folder strucutre following the template above.

**FORM-NAME:** Is the name of the form, in our case `practice`.

**STEP-NAME:** Is the name of a step of our form. As previously mentioned we will create a `proposal` step. If in the future you would like an extra step then you would simply create a new folder here similar to `proposal`.

**VERSION-DATE:** This date will be used by the application-management-service to determine the latest version that will be used. You can generate a date by entering the following command in your terminal: `date +%Y%m%d%H%M%S`. Use the output of this command as the folder name of VERSION-DATE



Lets create a new folder called `practice`. Inside that form we will create a folder for the step called Proposal. 








