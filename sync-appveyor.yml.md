```yml
version: 1.0.{build}
init:
- ps: >-
    git config --global user.name AutoUpdate

    git config --global user.email autoupdate@qw.thucfb.com

    git config --global credential.helper store

    Add-Content "$HOME\.git-credentials" "https://$($env:access_token):x-oauth-basic@github.com`n"
environment:
  access_token:
    secure: _
build: off
test: off
deploy_script:
- cmd: >-
    git checkout master

    git remote set-url origin https://github.com/jingyu9575/poedit-oss-unofficial.git

    git pull

    git push --follow-tags
```