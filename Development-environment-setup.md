# On Linux (CentOS/RHEL etc):
## Install git
`sudo ls`

`sudo yum install -y git`

`git --version`

## Configure git
`git config credential.helper store`

`git config --global user.name "your username"`

`git config --global user.email xxx+githubuserid@users.noreply.github.com`

`git config --global push.default simple`

`git config --global credential.helper 'cache --timeout 86400'`

## Clone repo
`cd ~`

`git clone https://github.com/janbrogger/LancasterAwadein/ LancasterAwadein`

`cd LancasterAwadein`

`git pull`

## Install RedHat OpenJDK
`yum-config-manager --enable rhel-7-server-optional-rpms`

`yum install java-11-openjdk-devel`

## Install Visual Studio Code
`sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc`

`sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'`

`yum check-update`

`sudo yum install -y code`

## Install Java Extensions Pack for Visual Studio Code
`code --install-extension  vscjava.vscode-java-pack`

## Install Maven
`sudo yum install -y maven`

`mvn -version`

## Start Visual Studio Code
`code ~/LancasterAwadein`
