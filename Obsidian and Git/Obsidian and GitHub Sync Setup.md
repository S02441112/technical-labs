1. GitHub steps
	1. [Create a new repository](https://github.com/new)
		- Fill out repository name
		- Repo visibility either public or private
		- Add REAMDME
	2. [Create personal access token (classic)]( https://github.com/settings/tokens)
		- Generate new token
			- Generate new token (classic)
			- Select main "repo" checkbox along with its sub options 
		- **Copy your personal access token**. You will not be able to see it again
2. Obsidian Steps
	1. Create and open new vault
	2. Install Git plugin
		-  Vault settings cog > Search > "Community plugins"
			- Under allow community plugins select "Exit Restricted mode"
		- Community plugins > Browse
			- Search "Git" by Vinzent03
			- Install and Enable
		- **Restart Obsidian**
	3. Clone repo
		- Ctrl + P to open Command Palette
			- search "Git: Clone an existing remote repo"
			- Enter remote URL "https:// GHP_TOKENHERE@github.com/YOURUSERNAME/REPONAME.git"
			- Enter directory to clone. This directory will be used as repo directory.
			- Leave depth of clone option empty (Press Enter)
	4. **Restart Obsidian**
3. Saving Obsidian vault to GitHub
	- Ctrl + P "Git: Commit-and-sync"
		- This will add any new and changed files inside the repository directory.

