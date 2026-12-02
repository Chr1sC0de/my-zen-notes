# Setting Up the GH CLI

Installing the
[gh cli](https://github.com/cli/cli/blob/trunk/docs/install_linux.md#debian),

```bash
(type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
	&& sudo mkdir -p -m 755 /etc/apt/keyrings \
	&& out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
	&& cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
	&& sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
	&& sudo mkdir -p -m 755 /etc/apt/sources.list.d \
	&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
	&& sudo apt update \
	&& sudo apt install gh -y 
```

Login,

```bash
gh auth login
```

Now setup the gh user

```bash
gh auth setup-git

USERNAME=$(gh api user --jq '.login')
NAME=$(gh api user --jq '.name // .login')
EMAIL=$(gh api user --jq '.email // ((.id | tostring) + "+" + .login + "@users.noreply.github.com")')

git config --global user.name "$NAME"
git config --global user.email "$EMAIL"

echo "GitHub user: $USERNAME"
echo "Git name:    $(git config --global user.name)"
echo "Git email:   $(git config --global user.email)"
```
