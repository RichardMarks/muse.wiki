## Get the SHA of the last commit to the current branch

### Long Form

```bash
git log -1 --pretty='%H' | cat
```

### Short Form

```bash
git log -1 --pretty='%h' | cat
```

## Get the Author/Email of the last commit to the current branch

### Author Name

```bash
git log -1 --pretty='%an' | cat

```
### Author Email

```bash
git log -1 --pretty='%ae' | cat
```

## Get the commit message of the last commit to the current branch

```bash
git log -1 --pretty='%B' | cat
```

## Get the date of the last commit to the current branch

### `Tue, 30 Nov 2021 09:55:08 -0600`

```bash
git log -1 --pretty='%aD' | cat
```

### `2021-11-30T09:55:08-06:00`

```bash
git log -1 --pretty='%aI' | cat
```

### `2021-11-30`

```bash
git log -1 --pretty='%as' | cat
```

## Get the current branch name or HEAD if detached

```bash
git rev-parse --abbrev-ref HEAD
```
