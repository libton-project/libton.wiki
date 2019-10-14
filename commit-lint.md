# how to use commit lint in project

1- add commit lint

```bash
yarn add --dev  @commitlint/cli @commitlint/config-conventional
```

add husky if not installed (libton add husky by default):

```bash
yarn add --dev husky
```

2- add `.commitlintrc.yml`

```yml
extends:
  - '@commitlint/config-conventional'
```

3- edit `.huskyrc.yml`

```
'hooks':
   'commit-msg': 'commitlint -E HUSKY_GIT_PARAMS'
```