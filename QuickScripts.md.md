## find and remove files
```bash
for st in $(mdfind -name ultdata); do rm -rf "$st"; done
```

## zip folder with pw

```bash
zip -er last_resort.zip attachments;

```