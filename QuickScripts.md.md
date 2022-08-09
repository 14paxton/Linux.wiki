## find and remove files
```bash
for st in $(mdfind -name ultdata); do rm -rf "$st"; done
```
