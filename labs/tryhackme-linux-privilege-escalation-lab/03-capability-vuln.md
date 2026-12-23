# Privilege Escalation with Capabilities

## Enumeration

Linux capabilities allow specific binaries to perform privileged operations without needing full SUID root permissions. We can check for binaries with capabilities set using:

```bash
getcap -r / 2>/dev/null
```

This returns commands that we, as a normal user, are able to execute with elevated privileges that would normally require root.

## Finding the vulnerable binary

In this case, the vulnerable binary was located at `/home/karen/vim`.

When we open it, it displays a screen where we can execute code. Typing `:` puts us into command mode, where we can paste the following Python code:

```
:py3 import os; os.setuid(0); print(os.getuid(), os.geteuid())
```

This will print:

```
0 0
```

Which confirms that our effective UID is now `0` (root).

## Getting a working shell

But how do we get an actual terminal from here?

We need to spawn `/bin/bash`, also through Python code:

```
:py3 import os; os.setuid(0); os.system("/bin/bash")
```

This spawns a root shell, but you'll notice it has a strange appearance — garbled characters, disordered text, overlapping letters, etc. (this happens because `vim`'s terminal handling conflicts with a normal interactive shell).

## Fixing the shell

You can fix this by simply typing:

```bash
reset
```

This restores normal terminal behavior, and you'll have a fully working root shell.

## Conclusion

We got root by abusing a Linux capability (`cap_setuid` on the `vim` binary via `getcap`), executing Python code through Vim's embedded interpreter, and fixing the resulting shell with `reset`.
