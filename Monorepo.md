# how to use libton inside of Monorepo

1- add husky:

```bash
# at the root directory of the repo
yarn add husky -W --dev
```

2- add the husky config file `.huskyrc.yml`

```yml
'hooks':
  'pre-commit': 'yarn workspaces run pre-commit'
```
or
```yml
'hooks':
  'pre-commit': 'lerna run pre-commit'
```
