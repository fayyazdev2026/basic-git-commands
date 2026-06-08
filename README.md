# basic-git-commands

First setup git: https://docs.github.com/en/get-started/git-basics/set-up-git

1. Stage and Commit Your Local Files
If you haven't committed your current code changes yet,save them locally first:
Stage all files: git add .Commit the files:
==git commit -m "Initial commit"==

2. Rename Your Default Branch (Optional)Most platforms now use main as the default branch instead of master. Ensure your local branch name matches your remote host by running:Rename branch: ==git branch -M main==

3. Link Your Local Repo to the Remote RepoCopy the repository URL (HTTPS or SSH) provided by your cloud Git provider, then run:Add remote origin: ==git remote add origin <PASTE_REMOTE_URL>==Verify the connection: ==git remote -v==

4. Push Code to the Remote Repository
Upload your local commits to the server:Push to main branch: ==git push -u origin main==
Note: The -u flag saves your preferences, so next time you can simply type git push

.⚠️ Handling Potential Errors"remote origin already exists": If your project was previously connected to a different repository, remove the old reference by running git remote remove origin before stepping through the instructions above."Updates were rejected because the remote contains work...": This happens if your online repository already has files (like a README or .gitignore) that you don't have locally. Run git pull origin main --rebase to merge them into your local workspace before pushing your code.If you run into any errors during these steps, let me know the exact error message you see on your terminal or whether your remote repository is empty or already contains files so I can help you troubleshoot.
