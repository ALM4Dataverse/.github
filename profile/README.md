<p align="center">
  <a href="https://alm4dataverse.github.io/"><img src="https://raw.githubusercontent.com/ALM4Dataverse/ALM4Dataverse/main/logo.png" alt="ALM4Dataverse" width="260"></a>
</p>

# Move Power Platform changes safely from development to production

**[ALM4Dataverse](https://github.com/ALM4Dataverse/ALM4Dataverse)** saves your Dataverse solutions in
source control, builds one numbered package, and deploys that same package to test and production
using GitHub Actions or Azure DevOps. A guided setup creates the workflows or pipelines for you.
It's free, open source and MIT-licensed.

| I want to… | Go to |
| --- | --- |
| See it working | [Watch the one-minute walkthrough](https://alm4dataverse.github.io/stable/setup-walkthrough/) |
| Decide whether it fits | [Compare it with Power Platform Pipelines and building your own](https://alm4dataverse.github.io/stable/concepts/why-alm4dataverse/) |
| Set it up from Windows | [Install ALM4Dataverse Setup and Dashboard in XrmToolBox](https://www.xrmtoolbox.com/plugins/Alm4Dataverse.XrmToolBox/) |
| Follow a first deployment | [GitHub Actions quickstart](https://alm4dataverse.github.io/stable/getting-started/quickstart-github/) or [Azure DevOps quickstart](https://alm4dataverse.github.io/stable/getting-started/quickstart-azdo/) |
| Read the documentation | [alm4dataverse.github.io](https://alm4dataverse.github.io/) |

![ALM4Dataverse guided setup, showing the settings for an application and the actions to preview and apply changes](https://raw.githubusercontent.com/ALM4Dataverse/ALM4Dataverse/main/docs/setup/screenshots/github-menu-existing-repository.png)

## Other tools for Dataverse

You can use each of these without ALM4Dataverse.

| Tool | Use it to |
| --- | --- |
| [Rnwood.Dataverse.Data.PowerShell](https://github.com/ALM4Dataverse/Rnwood.Dataverse.Data.PowerShell) ([docs](https://alm4dataverse.github.io/powershell/)) | Work with Dataverse data, metadata, solutions and customizations from PowerShell. |
| [Dataverse PowerShell Scripting Workspace](https://github.com/ALM4Dataverse/Rnwood.Dataverse.Data.PowerShell-ToolboxPlugins) ([docs](https://alm4dataverse.github.io/powershell-toolbox/)) | Write and run those scripts inside XrmToolBox or Power Platform ToolBox. |
| [Fake4Dataverse](https://github.com/ALM4Dataverse/Fake4Dataverse) ([docs](https://alm4dataverse.github.io/fake4dataverse/)) | Unit test plug-ins and .NET code without a live Dataverse environment. |
| [Dataverse Analyzers](https://github.com/ALM4Dataverse/ALM4Dataverse.DataverseAnalyzers) ([docs](https://alm4dataverse.github.io/dataverse-analyzers/)) | Find performance, reliability and security problems in C#, JavaScript and TypeScript code. |
| [Migration4Dataverse](https://github.com/ALM4Dataverse/Migration4Dataverse) ([docs](https://alm4dataverse.github.io/migration4dataverse/)) | Move data into Dataverse from files, databases and other services. Early proof of concept, not ready for production. |

## Parts of ALM4Dataverse

These have their own repositories, but you normally get them through guided setup.

- [ALM4Dataverse Setup and Dashboard](https://github.com/ALM4Dataverse/ALM4Dataverse-ToolboxPlugins):
  the XrmToolBox and Power Platform ToolBox tool.
- [Azure DevOps extensions](https://github.com/ALM4Dataverse/ALM4Dataverse-AzDOExtensions): pipeline
  tasks that sign in to Power Platform, including without a stored secret.

## Get help

[Troubleshoot a failed run](https://alm4dataverse.github.io/stable/usage/troubleshooting/) or
[report a problem](https://github.com/ALM4Dataverse/ALM4Dataverse/issues).
