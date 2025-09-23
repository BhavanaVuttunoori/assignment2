# 1. INSTALL GIT FOR WINDOWS
# Download the installer from https://git-scm.com/download/win
# Run the installer and accept default options.

# 2. INSTALL PYTHON FOR WINDOWS
# Visit https://www.python.org/downloads/
# Download "Python 3.XX" (latest version).
# During installation, CHECK the box "Add Python to PATH".
# Finish installation and restart your terminal.

# 3. OPEN GIT BASH or CMD

# 4. CONFIGURE GIT GLOBAL SETTINGS (helps track all your contributions)
git config --global user.name "Your Name"           # Replace with your GitHub name
git config --global user.email "your@email.com"      # Replace with your GitHub email
git config --list                                   # Confirm settings

# 5. GENERATE SSH KEY FOR SECURE GITHUB COMMUNICATION
ssh-keygen -t ed25519 -C "your@email.com"           # Press Enter at all prompts to accept defaults
eval "$(ssh-agent -s)"                              # Start the SSH agent
ssh-add ~/.ssh/id_ed25519                           # Register your SSH key

# 6. COPY YOUR PUBLIC KEY TO THE CLIPBOARD
cat ~/.ssh/id_ed25519.pub | clip

# 7. ADD YOUR KEY TO GITHUB (required only once per computer)
# - Go to https://github.com/settings/keys
# - Click "New SSH Key", paste your key from clipboard, then Save

# 8. TEST YOUR GITHUB CONNECTION (should say "successfully authenticated")
ssh -T git@github.com

# 9. CLONE YOUR REPOSITORY TO BEGIN WORKING LOCALLY
git clone <your-repo-url>      # Replace with your project's SSH repo URL from GitHub
cd <your-repo-name>

# 10. CREATE AND ACTIVATE VIRTUAL ENVIRONMENT (keeps project dependencies isolated)
python -m venv venv
venv\Scripts\activate.bat

# 11. INSTALL REQUIRED PYTHON PACKAGES (from requirements.txt file provided by your project)
pip install --upgrade pip
pip install -r requirements.txt

# 12. (OPTIONAL) INSTALL DOCKER DESKTOP
# Download Docker for Windows from https://www.docker.com/products/docker-desktop/
# Install it and reboot if required

# Build Docker image (if your project supports Docker):
docker build -t myproj .
# Start a container:
docker run -it --rm myproj

# 13. RUN YOUR MAIN PYTHON PROJECT FILE
# Adjust this command if your entry point isn’t main.py!
python main.py

# 14. ADD, COMMIT, AND PUSH CHANGES TO GITHUB
git add .
git commit -m "Finished assignment/feature"
git push origin main           # or your branch

# 15. SUBMIT your repository link as requested by your instructor!

# -- Notes --
# - You only need SSH key setup and Docker installation ONCE per machine.
# - Always activate your virtualenv ("venv\Scripts\activate.bat") before working!
# - For questions, paste your error/output and specify which step it happened on.
