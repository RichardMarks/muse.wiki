### Only check changed files from PR in CI environment

```bash
CI_MERGE_TARGET_BRANCH=dev

CI_MERGE_SOURCE_BRANCH=feature/cool-feature

npx prettier --config-precedence file-override --config ./.prettierrc.js --check $(git diff --name-only $CI_MERGE_SOURCE_BRANCH $CI_MERGE_TARGET_BRANCH | xargs)
```
