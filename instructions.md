# Setup Instructions

## Move This Project to Your Repos Folder

This project should live in your git repos directory, not Dropbox. Dropbox can cause sync conflicts with git.

### Steps:

1. **Copy this folder** to your repos location:
   ```bash
   cp -r "/Users/scunning/Library/CloudStorage/Dropbox-MixtapeConsulting/scott cunningham/2. Spider_League" ~/users/scunning/spider-league
   ```

2. **Tell Claude the new path** (should be something like):
   ```
   ~/users/scunning/spider-league
   ```

3. Claude will then:
   - Initialize git
   - Create the GitHub repository
   - Set up the full project folder structure
   - Create README.md files for each folder

---

**Note:** You can keep a copy in Dropbox for backup/reference, but active development should happen in the git repo.
