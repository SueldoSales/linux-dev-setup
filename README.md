# 🐧 My Standard Linux Setup

This guide documents every step needed to set up a complete development environment after a fresh Ubuntu/Debian Linux install.

## 📋 Table of Contents

- [Prerequisites](#-prerequisites)
- [Essential System Packages](#-essential-system-packages)
- [Git Setup](#-git-setup)
- [Terminal and Shell](#️-terminal-and-shell)
- [Web Development Environment](#-web-development-environment)
  - [Apache](#apache)
  - [PHP](#php)
  - [PHPMyAdmin](#phpmyadmin)
- [Node.js and JavaScript Tools](#-nodejs-and-javascript-tools)
- [Applications and Editors](#️-applications-and-editors)
- [Fonts and Customization](#-fonts-and-customization)
- [Automated Install Script](#-automated-install-script)
- [Post-Install Checks](#-post-install-checks)
- [Troubleshooting](#-troubleshooting)

## 🔧 Prerequisites

Before you start, make sure that:

- You have sudo privileges
- The system is up to date
- You have an internet connection

```shell
# Update the system
sudo apt update && sudo apt upgrade -y

# Check the system version
lsb_release -a
```

## 📦 Essential System Packages

Install the basic tools needed for development and system administration:

```shell
sudo apt -y install \
  vim vim-scripts \
  unzip zip p7zip-full \
  htop iotop \
  wget lynx curl \
  locate \
  ssh \
  nano \
  build-essential \
  software-properties-common \
  apt-transport-https \
  ca-certificates \
  gnupg \
  lsb-release
```

**Check:**

```shell
# Test a few of the installed tools
htop --version
curl --version
```

## 🔐 Git Setup

Install and configure Git for version control:

```shell
# Install Git
sudo apt install git

# Set your user (replace with your own details)
git config --global user.name "Your Full Name"
git config --global user.email "your.email@example.com"

# Additional recommended settings (optional)
git config --global init.defaultBranch main
git config --global core.editor vim
git config --global pull.rebase false
```

**Check:**

```shell
git --version
git config --list
```

## 🖥️ Terminal and Shell

### ZSH with Oh My Zsh

Install and configure a more powerful, customizable terminal:

```shell
# Install ZSH
sudo apt install zsh

# Install Oh My Zsh
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# Set ZSH as the default shell
chsh -s $(which zsh)
```

**Recommended plugins** (edit `~/.zshrc`):

```shell
plugins=(git node npm yarn docker docker-compose)
```

**Check:**

```shell
echo $SHELL
zsh --version
```

## 🌐 Web Development Environment

### Apache

```shell
# Install Apache and the PHP module
sudo apt install apache2 libapache2-mod-php

# Enable useful modules
sudo a2enmod rewrite
sudo a2enmod ssl

# Configure the default site (optional)
sudo vim /etc/apache2/sites-available/000-default.conf

# Restart Apache
sudo systemctl restart apache2
sudo systemctl enable apache2
```

**Check:**

```shell
sudo systemctl status apache2
curl -I localhost
```

### PHP

```shell
# Install PHP and essential extensions
sudo apt install php php-mysql php-json php-curl php-gd php-intl \
  php-pspell php-xml php-xmlrpc php-zip php-cli php-ldap php-mbstring \
  php-bcmath php-soap aspell graphviz

# Configure PHP (optional)
sudo vim /etc/php/*/apache2/php.ini
```

**Check:**

```shell
php --version
php -m | grep -E "(mysql|curl|gd)"
```

### PHPMyAdmin

```shell
# Install PHPMyAdmin
sudo apt install phpmyadmin

# Configure Apache for PHPMyAdmin
sudo ln -s /etc/phpmyadmin/apache.conf /etc/apache2/conf-available/phpmyadmin.conf
sudo a2enconf phpmyadmin

# Reload Apache
sudo systemctl reload apache2
```

**Check:**

```shell
curl -I localhost/phpmyadmin
```

## 🟢 Node.js and JavaScript Tools

### NVM (Node Version Manager)

```shell
# Install NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Reload the shell, or run:
source ~/.bashrc
# or, if you use zsh:
source ~/.zshrc

# Install the latest LTS version of Node.js
nvm install --lts
nvm use --lts
nvm alias default node
```

### Yarn

```shell
# Enable Corepack (ships with Node.js 16+)
corepack enable

# Or install it globally
npm install -g yarn
```

**Check:**

```shell
node --version
npm --version
yarn --version
```

## 🛠️ Applications and Editors

### Google Chrome

```shell
# Download and install Google Chrome
wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" | sudo tee /etc/apt/sources.list.d/google-chrome.list
sudo apt update
sudo apt install google-chrome-stable
```

### Visual Studio Code

```shell
# Add Microsoft's official repository
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /etc/apt/trusted.gpg.d/
echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/trusted.gpg.d/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" | sudo tee /etc/apt/sources.list.d/vscode.list
sudo apt update
sudo apt install code
```

### Local (LocalWP)

```shell
# Download from the official page: https://localwp.com/
# Or use wget (check for the latest version)
wget https://cdn.localwp.com/releases-stable/6.7.0+6387/local-6.7.0-linux.deb
sudo dpkg -i local-*.deb
sudo apt-get install -f  # Fix dependencies if needed
```

**Check:**

```shell
google-chrome --version
code --version
```

## 🔤 Fonts and Customization

### Cascadia Code

```shell
# Create the fonts directory
mkdir -p ~/.local/share/fonts

# Download Cascadia Code
wget -O cascadia-code.zip https://github.com/microsoft/cascadia-code/releases/latest/download/CascadiaCode.zip

# Extract and install
unzip cascadia-code.zip -d cascadia-code
cp cascadia-code/ttf/*.ttf ~/.local/share/fonts/

# Refresh the font cache
fc-cache -fv

# Clean up temporary files
rm -rf cascadia-code cascadia-code.zip
```

**Check:**

```shell
fc-list | grep -i cascadia
```

## 🚀 Automated Install Script

To make future installs easier, you can create an automated script:

```shell
#!/bin/bash
# Create the install-dev-environment.sh file
cat > install-dev-environment.sh << 'EOF'
#!/bin/bash

echo "🐧 Starting development environment install..."

# Update the system
sudo apt update && sudo apt upgrade -y

# Essential packages
sudo apt -y install vim vim-scripts unzip zip p7zip-full htop iotop wget lynx curl locate ssh nano build-essential software-properties-common apt-transport-https ca-certificates gnupg lsb-release

# Git
sudo apt install git -y

# ZSH
sudo apt install zsh -y

# Apache and PHP
sudo apt install apache2 libapache2-mod-php php php-mysql php-json php-curl php-gd php-intl php-pspell php-xml php-xmlrpc php-zip php-cli php-ldap php-mbstring php-bcmath php-soap aspell graphviz -y

# PHPMyAdmin
sudo apt install phpmyadmin -y

echo "✅ Basic install complete!"
echo "📝 Remember to set up manually:"
echo "   - Git (user.name and user.email)"
echo "   - Oh My Zsh"
echo "   - NVM"
echo "   - Google Chrome"
echo "   - VS Code"
echo "   - Local"
echo "   - Cascadia Code"
EOF

chmod +x install-dev-environment.sh
```

## ✅ Post-Install Checks

Run these commands to check that everything was installed correctly:

```shell
# Check services
sudo systemctl status apache2
sudo systemctl status mysql  # If MySQL was installed

# Check versions
git --version
php --version
node --version
npm --version
yarn --version

# Check web access
curl -I localhost
curl -I localhost/phpmyadmin
```

## 🔧 Troubleshooting

### Common Problems

**Apache won't start:**

```shell
sudo systemctl status apache2
sudo journalctl -u apache2
sudo apache2ctl configtest
```

**PHPMyAdmin not reachable:**

```shell
sudo a2enconf phpmyadmin
sudo systemctl reload apache2
```

**NVM command not found:**

```shell
source ~/.bashrc
# or
source ~/.zshrc
```

**Apache permissions:**

```shell
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

### Useful Logs

- Apache: `/var/log/apache2/error.log`
- PHP: `/var/log/apache2/error.log` or `/var/log/php*.log`
- System: `journalctl -f`

---

## 📚 Additional Resources

- [Oh My Zsh Documentation](https://github.com/ohmyzsh/ohmyzsh/wiki)
- [NVM Repository](https://github.com/nvm-sh/nvm)
- [PHP Configuration](https://www.php.net/manual/en/configuration.php)
- [Apache Documentation](https://httpd.apache.org/docs/)

---
