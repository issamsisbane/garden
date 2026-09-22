---
creation date: 2026-08-04-19:10:23
modification date: 2026-08-04-19:10:23
imageNameKey: Interactive_command_and_redirection_to_file
---
We can use tee to view the result of a command in the terminal and redirect it to a file too :

```bash
ls -al | tee test.txt
```