---
url: /mod/ls/cookbook-2.md
---

# x ls (2) - View System Information

## View Process Information

`x ls :ps` provides an interactive APP that helps users quickly view all running processes in the current system and their basic information (such as process ID, memory usage, etc.). It is suitable for users who need to frequently check and control processes.

```sh
x ls :ps
```

![x ls :ps 1](/image/mod/ls.2_1.webp)

![x ls :ps 2](/image/mod/ls.2_2.webp)

- In the interactive APP:
   - Users can use keyboard shortcuts to browse different processes and view the detailed information of each process.
   - After selecting a process and pressing Enter, a shortcut operation menu will be provided for the next step, such as viewing detailed information, ending the process, etc.

## View CPU Information

`x ls :cpu` can quickly view the CPU configuration and status information of the current system, including the processor model, number of cores, number of threads, etc.

```sh
x ls :cpu
```

![x ls :cpu](/image/mod/ls.2_3.webp)

## View Virtual Memory Information

`x ls :mem` can display the virtual memory usage of the current system, including total memory, used memory, free memory, and other indicators.

```sh
x ls :mem
```

![x ls :mem](/image/mod/ls.2_4.webp)

---
[More] If you want to learn more about the ls module, please visit the x-cmd official website - x-cmd.com/mod/ls
