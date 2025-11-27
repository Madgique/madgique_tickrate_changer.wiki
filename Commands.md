# Madgique's Tickrate Changer Command Reference

## Basics

- `/tickrate [ticks per second]`  
  Changes the server & client tickrate.

- `/tickrate [ticks per second] server`  
  Changes the server tickrate only.

- `/tickrate [ticks per second] client`  
  Changes the client tickrate only.

- `/tickrate [ticks per second] [player name]`  
  Changes the specified player's tickrate.

## Management/Mapping (Command block, ComputerCraft, etc.)

- `/tickrate setdefault [ticks per second]`  
  Changes the server & client default tickrate.

- `/tickrate setdefault [ticks per second] --dontsave`  
  Changes the default tickrate without saving to config file.

- `/tickrate setdefault [ticks per second] --dontupdate`  
  Changes the default tickrate without updating connected clients.

- `/tickrate setdefault [ticks per second] --dontsave --dontupdate`  
  Changes the default tickrate without saving or updating clients.

## Informational

- `/tickrate`  
  Shows the current tickrate of the server, client, and the default tickrate.

- `/tickrate help`  
  Shows command examples.

## Aliases

All commands can be used with these alternative names:

- `/ticks`  
- `/tickratechanger`  
- `/trc`  
- `/settickrate`

<details>
<summary>## Examples</summary>

- `/tickrate 10`
- `/tickrate 40 server`
- `/tickrate 20 client`
- `/tickrate 15 Steve`
- `/tickrate setdefault 20`
- `/tickrate setdefault 30 --dontsave`
- `/trc 5`

</details>

## Permission Level

All tickrate commands require **operator permissions (level 2)** to execute.