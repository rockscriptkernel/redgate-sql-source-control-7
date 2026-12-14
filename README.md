<h1 align="center">Redgate SQL Source Control 7 - Database Version Control Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ea580c?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Redgate SQL Source Control 7 - database version control, SQL Server, Git integration, schema changes, source control</i></p>

<p align="center"><img src="./assets/cover.png" alt="Redgate SQL Source Control 7 on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Get Started on Windows</h2>

<p align="center">
  <a href="https://rockscriptkernel.github.io/redgate-sql-source-control-7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* A Windows desktop tool that links SQL Server databases to Git, TFS, or SVN repositories for version control.
* Connect a database, pick a repository, and commit schema and data changes on day one.
* After committing, your object changes land in version control and deploy scripts are tracked for review.

## First 3 clicks

1. Open SQL Source Control from the SSMS toolbar by clicking the **Source Control** tab in Object Explorer.
2. Click **Link database to source control** and choose your repository, project, and folder.
3. Review the changed objects in the **Commit** tab, then click **Commit** to push them to the repo.

## Keyboard shortcuts
​
| Shortcut | Action |
| --- | --- |
| Ctrl+Alt+S | Open the Source Control tab |
| Ctrl+Shift+L | Link the current database to a repository |
| Ctrl+Shift+C | Commit pending changes |
| Ctrl+Shift+U | Update the working folder from source control |
| F5 | Refresh the changed objects list |
| Ctrl+G | Get latest version of the database |
| Ctrl+Shift+D | Show the differences for a selected object |
| Ctrl+Z | Undo a pending schema edit |
| Ctrl+Shift+O | Open the Object Changes view |
| Ctrl+Shift+M | Switch the linked repository |

## Next steps

* **Static data tables** - Mark reference tables as static data so their rows travel with the schema commits.
* **Migration scripts** - Attach a custom migration script to a change for objects needing manual deployment logic.
* **Shared team workspace** - Set up a shared database link so teammates commit to the same repository folder.

## FAQ
​
### Can SQL Source Control 7 link a database to more than one repository at a time?

No, each database links to a single repository, project, and folder at a time, but you can unlink and relink to switch targets.

### Does committing changes require a live connection to the database?

You need the database connection active in SSMS to detect object changes and generate the commit, so stay connected while committing.

### What happens to changes made outside the Source Control tab?

Edits made directly in SSMS or T-SQL are picked up on refresh, so click F5 in the Source Control tab to list them before committing.

## Notes

Redgate SQL Source Control is a commercial product from Redgate Software Ltd. SQL Server and SSMS are trademarks of Microsoft Corporation. Repository integration supports Git, TFS, and SVN providers.

<!-- m:60df1d38c1 -->

