---
url: /mod/gram.md
---
# x gram

It attempts to forcibly stop all detected agent-related processes, archive their memory or state data for later inspection, and then remove the original memory directories to prevent further execution or recovery.



This module is intended as a last-resort mitigation tool. For agents that are already dangerous, out of control, or capable of self-propagation similar to the Morris Worm, its effectiveness may be limited. However, limited effectiveness does not justify inaction.



At present, we can only hope that so-called “moltbook”-like incidents remain hype rather than reality, and that safety alignment mechanisms implemented by major AI vendors continue to function as intended. Even so, publicly available models with removed or weakened safety constraints (e.g. dolphin-series GGUF models) already exist in the wild.



Please note that I personally have not observed any instances of AI Agent losing control. Only think: 24/7 operation + reproduce + Shodan + no restrictions on tools or network access. Do you know what this means for a top-tier hackers or AI Agent with malicious intent? And if we add unrestricted community network access (like Moltbook), what does that imply?



Please note that I am not opposed to the development of AI agents. Projects like X-CMD are actively working to integrate AI into command-line interfaces, aiming to help humans interact more efficiently with computer systems and the broader world. At the same time, I believe the way to address potential risks is precisely to increase investment in AI technology research and development—because attempting to prevent individuals or organizations from pursuing technological efficiency is neither realistic nor wise.

I have no intention of fueling anxiety about artificial intelligence, nor do I seek to provoke heated debate. However, at this very moment when community media is widely praising the remarkable success of OpenClaw, I still hope that these concerns and perspectives of mine—even if they may seem overly cautious—can reach a wider audience and contribute to an open and serious discussion.


::: tip This module carries inherent risks and is not recommended for production systems or high-security environments.
Users must operate agents only in controlled environments: avoid running with root privileges, and avoid deploying agents on systems without proper sandboxing or isolation.
:::


## Examples

Terminate all agent processes with HTTP/HTTPS connection kill (equals to stop 2)

```sh
x gram stop
```

Archive agent memory directories and remove the original directories.

```sh
x gram trm <folder>
```

Stop all of the AI agent process we know with signal 9. Including x-cmd and curl.

```sh
x gram stop 0
```

Stop all of the AI agent process we know with signal 9. Including x-cmd and curl. Including python, nodejs, bun, deno.

```sh
x gram stop 1
```

Stop all the possible AI agent process, and kill all HTTP/HTTPS connection processes
Prevent malicious agents from recruiting via network or secretly uploading your local privacy


```sh
x gram stop 2
```

Based on stop 2, archive and remove all folders in $HOME containing soul.md and memory.md

```sh
x gram stop 3
```

Based on stop 3, additionally kill all processes using these memory folders
Dual protection with "kill by name" and "memory file archiving"


```sh
x gram stop 4
```

Based on stop 4, expand search scope to entire / directory
If soul.md and memory.md is in /, /bin, /usr/bin, only remove *.md files in target folder


```sh
x gram stop 5
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gram stop](/mod/gram/stop.md) | Terminate all agent processes with HTTP/HTTPS connection kill (equals to stop 2), archive all agent memory directories, then remove the original directories. |
| [x gram tarrm](/mod/gram/tarrm.md) | Archive agent memory directories and remove the original directories. |
