# Welcome to the marketing-resources wiki!

## Crowdin connection

### Configuration file
Location: Configuration/crowdin.yml

```yaml
project_id: 102 =  The unique ID within Crowdin
api_token_env: CROWDIN_PERSONAL_TOKEN = The Secret name within the repository settings
base_path: = Where to start in the repository
base_url: "https://joomla.crowdin.com" = Is the main Crowdin address for Joomla.
preserve_hierarchy: true = Save directory structure on server
```

**Files** [Crowdin Configuration File](https://support.crowdin.com/enterprise/configuration-file/)

There are various ways to do the configuration file and as well various options to let the system take the actions you want.
The below method is the one mostly used in our projects.
You have a source (which file), a dest (where should it be in Crowdin), translation (how should the translation be downloaded and stored), type (which filetype should it use).

```yaml
files:
  - source: /Brochures/Joomla4/en-GB/joomla4-2021.idml
    dest: 'Brochures/joomla4-2021.idml'
    translation: /Brochures/Joomla4/%locale%/joomla4-2021.idml
    type: idml
```
### Github Actions
https://support.crowdin.com/github-crowdin-action/