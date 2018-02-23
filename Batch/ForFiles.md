# Forfiles

utility on newer servers, and windows 7+ - note different versions

```cmd
#old versions of util
forfiles -p "D:\home\site\wwwroot\logs" -s -m *.log -d 7 -c "cmd /c del @path"

#new versions of util on windows 7 plus
forfiles /p "D:\home\site\wwwroot\logs" /s /m *.* /D -7 /C "cmd /c del @path"
```

Would delete all log files older than 7 days