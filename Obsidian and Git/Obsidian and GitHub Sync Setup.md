## Prerequisites
- [GitHub](https://github.com/signup) account
- [Obsidian](https://obsidian.md/download) desktop application 
- [Git](https://git-scm.com/install/) installed on system
## GitHub Repository Setup
### Create a new repository
1. Navigate to [Create a new repository](https://github.com/new)
2. Configure the repository:
	- **Repository name:** Choose a name for your Obsidian vault.
	- **Visibility:** Public or Private.
	- **Initialize Repository:** Enable add a README file.  
3. Select **create repository**.
### Create a Personal Access Token (PAT)
1.  Navigate to [GitHub: Create personal access token]( https://github.com/settings/tokens).
2. Select **Generate new token > Generate new token (classic)**.
3. Configure the token: 
	- Select the repo scope along with its required sub-options.
4. Select **Generate token**.
5. **Copy and securely store your token**. It will not be displayed again.
> **Warning:** Your personal access token grants access to your GitHub repositories according to its permissions. Treat it like a password. Do not share it, commit it to a repository, or store it in plain-text documentation.
## Obsidian Configuration
### Vault Creation
1. Open Obsidian.
2. Select **Create new vault**.
3. Enter a vault name and choose its storage location.
4. Create and open the vault.
### Install Git Community Plugin
1.  Open **Settings** (gear icon).
2. Navigate to **community plugins**.
3. If prompted, select **Turn on community plugins** or **Exit Restricted Mode**.
4. Select **Browse**.
5. Search for **Git** by Vinzent03.
6. Select **Install**, then **Enable**.
7. **Restart Obsidian**.
## Connect Obsidian to GitHub
### Clone Remote Repository
1. Open the Command Palette using `Ctrl + P`.
2. Search for and select **Git: Clone an existing remote repo**.
3. Enter the remote repository URL using the following format:
    `https://YOUR_USERNAME@github.com/YOUR_USERNAME/REPOSITORY_NAME.git`
4. Authenticate when prompted using your GitHub credentials and PAT, if requested.
5. Select the directory where the repository should be cloned.
    - This directory will become the local Git repository.
    - Select the cloned repository directory as your Obsidian vault.
	- Do not create another vault inside the cloned repository directory.
6. When prompted for the clone depth, leave the field empty and press `Enter`.
7. **Restart Obsidian** if necessary to load the cloned repository as your vault.
## Synchronize Obsidian Changes with GitHub
### Commit and Sync
1. Make changes to your Obsidian vault.
2. Open the Command Palette using `Ctrl + P`.
3. Search for and select **Git: Commit-and-sync**.
4. The plugin will:
    - Stage new and modified files.
    - Create a Git commit.
    - Synchronize changes with the remote GitHub repository.
### Verify Synchronization
1. Navigate to your GitHub repository.
2. Refresh the repository page.
3. Verify that your latest vault changes appear in the repository.
### Auto sync with GitHub Repository
1. Open **Settings** (gear icon).
2. Navigate to **Community Plugins > Git > Automatic**.
3. Configure the following:
   - **Auto commit-and-sync interval:** 5 minutes.
4. Navigate to **Community Plugins > Git > Sync**.
5. Enable **Pull on Startup**.
