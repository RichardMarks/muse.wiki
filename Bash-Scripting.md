### Recursively Finding Files

Get a list of all files that meet the following criteria:
+ Contains the string `EXISTS`
+ Does *not* contain the string `MISSING`
+ Are descendants of `path`

```bash
grep -L "MISSING" $(grep -rl "EXISTS" path)
```

+ `-L` prints name of each file that does not match the pattern
+ `-l` prints name of each file that matches the pattern
+ `-r` recursively search from the given path

See the [documentation for grep](https://www.man7.org/linux/man-pages/man1/grep.1.html) for more details.


### Batch Converting WEBP images to PNG using FFMPEG

```bash
for x in ls *.webp; do ffmpeg -i "$x" "${x%.webp}.png"; done
```