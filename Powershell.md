## Contents

## Basics

```ps
Get-Alias ls
Get-Help Get-Content -Full

# Interactive sessions
Enter-PSSession SomeServer
Exit-PSSession

# Run a remote command
Invoke-Command -ComputerName Server01, Server02 -ScriptBlock {Get-UICulture}

# Run a script
Invoke-Command -ComputerName Server01, Server02 -FilePath c:\Scripts\DiskCollect.ps1

# Show all the properties of an object
Get-Member

# Access the value of a member

```

## Special characters

|Special character |Meaning|
|------------------|-------|
|`"`| The beginning (or end) of quoted text|
|`#`| The beginning of a comment|
|`$`| The beginning of a variable|
|`&`| Reserved for future use|
|`( )`| Parentheses used for subexpressions|
|`;`| Statement separator|
|`{ }`| Script block|
|`|`| Pipeline separator|
|`| Escape character|

