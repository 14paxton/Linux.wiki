## find and remove files
```bash
for st in $(mdfind -name ultdata); do rm -rf "$st"; done
```

## zip folder with pw

```bash
zip -er last_resort.zip attachments;

```

## mac get local ip
```bash
osascript -e "IPv4 address of (system info)"
```
```bash
ifconfig | grep "inet " 
```