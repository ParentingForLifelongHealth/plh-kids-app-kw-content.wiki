Overview of Translations within Open-App-Builder [here](https://open-app-builder.com/authors/translations/)

## Workflow for Translations
* Run action to push source strings to Crowdin [here](https://github.com/ParentingForLifelongHealth/plh-kids-app-kw-content/actions/workflows/translations_up.yml)
* This will create a new PR in the central [translations repo](https://github.com/IDEMSInternational/plh-digital-content) 
* Once this PR is merged, the source strings will automatically appear in Crowdin via this [integration](https://idems.crowdin.com/u/projects/3/integrations/system/github)
* Translate strings in Crowdin. [Corwding Project](https://idems.crowdin.com/u/projects/3/l/ar). See `PLH-Digital-Content/main/translations/Dayem App/en`
* This will create a new PR in the central [translations repo](https://github.com/IDEMSInternational/plh-digital-content) 
* Once PR is merged, run action to pull translated string back to content Repo [here](https://github.com/ParentingForLifelongHealth/plh-kids-app-kw-content/actions/workflows/translations_down.yml)
* Pr will be created within this content repo with translations of all strings
