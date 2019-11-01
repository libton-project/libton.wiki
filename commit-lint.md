# how to use commit lint in project
## simple repos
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

## Monorepos

1- add commit lint at the root package

```bash
# at the root directory of the repo
yarn add --dev -W @commitlint/cli @commitlint/config-conventional @commitlint/config-lerna-scopes
```

add husky if not installed [more details](./Monorepo):

```bash
yarn add --dev -W husky
```

2- add `.commitlintrc.yml` at the root project

```yml
extends:
  - '@commitlint/config-conventional'
  - '@commitlint/config-lerna-scopes'
```

3- edit `.huskyrc.yml` at the root project

```
'hooks':
   'commit-msg': 'commitlint -E HUSKY_GIT_PARAMS'
```