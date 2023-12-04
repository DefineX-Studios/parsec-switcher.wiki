In powershell where ParsecSwitcher.exe is located:
```shell
.\ParsecSwitcher.exe <command>
```

For list of commands: 
```shell
.\ParsecSwitcher.exe -h
```


Usage
```
Usage: parsec-switcher-cli [options] [command]

CLI to Parsec Switcher functions

Options:
  -V, --version              output the version number
  -h, --help                 display help for command

Commands:
  list                       List the existing accounts
  add <username>             Add account with the given username
  switch <username>          Switch account with the given username
  delete <username>          Delete account with the given username
  setLoc <parsecInstallDir>  Manually set the location of parsec installation
  help [command]             display help for command
```