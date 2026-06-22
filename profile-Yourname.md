echo 'Your single line of text goes here' > profile-YOURNAME.md
# Initiate git in this directory
git init

# Check the status of files in this directory that could be committed (red)
git status

# Stage a file to be ready for a commit
git add profile-YOURNAME.md

# Check the change in status again once your file is staged for commit (green)
git status

# Make the commit with an accompanying message describing the change
git commit -m "First Commit"
