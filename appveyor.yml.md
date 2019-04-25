```yml
version: 1.0.{build}
skip_non_tags: true
image: Visual Studio 2017
configuration: Release
install:
- cmd: >-
    git submodule update --init --recursive

    nuget restore
build:
  project: Poedit2.sln
  verbosity: minimal
after_build:
- ps: >-
    mkdir dist

    copy Release\*.dll, Release\*.exe, Release\*.dat, Release\GettextTools, Release\Resources, Release\Translations, deps\icu4c\bin\*.dll dist -Recurse
artifacts:
- path: dist
  name: poedit-oss-unofficial
deploy:
- provider: GitHub
  auth_token:
    secure: _
  artifact: poedit-oss-unofficial
  force_update: true
```