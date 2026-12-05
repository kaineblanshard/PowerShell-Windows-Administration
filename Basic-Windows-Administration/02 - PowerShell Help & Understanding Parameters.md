# PowerShell Help & Understanding Parameters

# Overview

Started practising how to use PowerShell's built-in help system to understand commands, their parameters and how to use them.

## What I Practised

### Get-Help

Used `Get-Help` to understand what different PowerShell commands do and how to use them.

Examples:

powershell
Get-Help Get-ADUser
Get-Help Get-ADUser -Examples
Get-Help Get-ADUser -Full


### Understanding Parameters

Practised identifying optional and mandatory parameters using command syntax.

Get-Command Get-ADUser -Syntax

Learned that:
- Square brackets around a parameter indicate that it is optional in that syntax.
- Parameters can have different requirements depending on the parameter set.
- Some parameters allow positional arguments

### Identity vs Filter

Practised understanding the difference between finding a specific AD user and searching for users matching certain conditions.

powershell
Get-ADUser -Identity "Adam White"

Get-ADUser -Filter "Department -eq 'IT'"

Get-ADUser -Filter "Enabled -eq 'False'"


- `-Identity` looks up a specific account.
- `-Filter` searches for accounts matching specified conditions.
- `-eq` means equals.
- `-and` allows multiple conditions to be combined.
