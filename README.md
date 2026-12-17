# Hubleto Cloud External Apps

This repository hosts the list of external apps that can be installed on accounts on the Hubleto Cloud.
If you are developing an app that you would like to use on Hubleto Cloud, follow the steps below to get
your app approved on Hubleto Cloud.

The whole process is described in the developer guide:
[Publishing external apps](https://developer.hubleto.com/v2/docs/erp/apps/publishing-external-apps).

## Adding your own app to the repository

1. **Private repositories only:** add our [Hubleto External Apps Manager](https://github.com/apps/hubleto-external-apps-manager)
   to your GitHub account or organization and give it access to your app's repository. Public repositories don't need it.
2. Fork this repository. In the folder of the Hubleto release your app is made for (e.g. `dev-main`), edit `composer.json`
   and submit a pull request with the following changes:
   - Add your GitHub repository to the `repositories` array.

     For a **public** repository:
     ```json
     {
       "type": "vcs",
       "url": "https://github.com/ORGANIZATION/REPOSITORY"
     }
     ```

     For a **private** repository (see the FAQ for `INSTALLATION_ID`):
     ```json
     {
       "type": "vcs",
       "url": "https://github.com/INSTALLATION_ID/ORGANIZATION/REPOSITORY"
     }
     ```
   - Add your app to the `require` list:

     ```json
     "ORGANIZATION/APP-NAME": "1.0"
     ```
     > **Important!** Wildcards and ranges are forbidden in the package version. You must set it to an exact value.
3. Our team will then review your submitted app and approve or decline it.

## FAQ

1. **Do I need the Hubleto External Apps Manager for a public repository?**

    No. Hubleto Cloud downloads public repositories directly. You need it only for private repositories.

2. **How do I determine the `INSTALLATION_ID`?**

    Go to the [Integration settings](https://github.com/settings/installations) of your GitHub account or the GitHub
    account of your organization. Click *Configure* on the Hubleto External Apps Manager. You should land on a website
    with the URL of the following form: `https://github.com/settings/installations/INSTALLATION_ID`

3. **I made my public repository private. What do I do?**

    Install the Hubleto External Apps Manager, give it access to the repository and submit a pull request which changes
    the repository URL to the form with `INSTALLATION_ID`.

4. **The approved version of my app is already deprecated. What do I do?**

    To bump up the version of your Hubleto app, simply submit a new pull request.
