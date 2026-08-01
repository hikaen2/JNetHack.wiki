Welcome to the JNetHack wiki!


JNetHackには2つの記念的バージョンがある。
JNetHack 1.1.5 (NetHack 3.2.3) と JNetHack 3.4.3 である。




```mermaid
---
config:
  gitGraph:
    mainBranchName: 'nethack'
---
gitGraph BT:
   commit id: "3.1.3"
   branch jnethack
   commit id: "0.1.8"
   commit id: "0.1.9"
   commit id: "0.2.0"
   commit id: "0.2.1"
   commit id: "0.2.2"
   commit id: "0.2.3"
   commit id: "0.2.4"
   commit id: "0.3.0"
   commit id: "0.3.1"
   commit id: "1.0.0"
   commit id: "1.0.1"
   commit id: "1.0.2"
   commit id: "1.0.3"
   checkout nethack
   commit id: "3.2.0"
   commit id: "3.2.1"
   checkout jnethack
   merge nethack
   commit id: "1.0.4"
   commit id: "1.0.5"
   commit id: "1.0.5.2"
   commit id: "1.0.5.4"
   commit id: "1.0.5.4.1"
   checkout nethack
   commit id: "3.2.2"
   checkout jnethack
   merge nethack
   commit id: "1.0.6"
   commit id: "1.0.6.1"
   commit id: "1.0.6.3"
   commit id: "1.0.7"
   commit id: "1.1.0"
   commit id: "1.1.1"
   commit id: "1.1.2"
   commit id: "1.1.3"
   checkout nethack
   commit id: "3.2.3"
   checkout jnethack
   merge nethack
   commit id: "1.1.4"
   commit id: "1.1.5"
   checkout nethack
   commit id: "3.3.0"
   checkout jnethack
   merge nethack
   commit id: "1.2.0α"
   commit id: "1.2.0β"
   checkout nethack
   commit id: "3.3.1"
   commit id: "3.4.0"
   checkout jnethack
   merge nethack
   commit id: "3.4.0-0.1"
   commit id: "3.4.0-0.2"
   commit id: "3.4.0-0.3"
   commit id: "3.4.0-0.4"
   commit id: "3.4.0-0.5"
   commit id: "3.4.0-0.6"
   commit id: "3.4.0-0.7"
   commit id: "3.4.0-0.8"
   commit id: "3.4.0-0.9"
   commit id: "3.4.0-0.10"
   checkout nethack
   commit id: "3.4.1"
   checkout jnethack
   merge nethack
   commit id: "3.4.1-0.1"
   commit id: "3.4.1-0.2"
   commit id: "3.4.1-0.3"
   commit id: "3.4.1-0.4"
   checkout nethack
   commit id: "3.4.2"
   checkout jnethack
   merge nethack
   commit id: "3.4.2-0.1"
   commit id: "3.4.2-0.2"
   checkout nethack
   commit id: "3.4.3"
   checkout jnethack
   merge nethack
   commit id: "3.4.3-0.1"
   commit id: "3.4.3-0.2"
   commit id: "3.4.3-0.3"
   commit id: "3.4.3-0.4"
   commit id: "3.4.3-0.5"
   commit id: "3.4.3-0.6"
   commit id: "3.4.3-0.7"
   commit id: "3.4.3-0.8"
   commit id: "3.4.3-0.9"
   commit id: "3.4.3-0.10"
   commit id: "3.4.3-0.11"

```




```mermaid
---
config:
  gitGraph:
    mainBranchName: 'major'
---
gitGraph BT:
   commit id: "3.1"
   branch minor
   commit id: "3.1.0"
   commit id: "3.1.1"
   commit id: "3.1.2"
   commit id: "3.1.3"
   branch jnethack
   commit id: "0.1.8"
   commit id: "0.1.9"
   commit id: "0.2.0"
   commit id: "0.2.1"
   commit id: "0.2.2"
   commit id: "0.2.3"
   commit id: "0.2.4"
   commit id: "0.3.0"
   commit id: "0.3.1"
   commit id: "1.0.0"
   commit id: "1.0.1"
   commit id: "1.0.2"
   commit id: "1.0.3"
   checkout major
   commit id: "3.2"
   checkout minor
   merge major
   commit id: "3.2.0"
   commit id: "3.2.1"
   checkout jnethack
   merge minor
   commit id: "1.0.4"
   commit id: "1.0.5"
   commit id: "1.0.5.2"
   commit id: "1.0.5.4"
   commit id: "1.0.5.4.1"
   checkout minor
   commit id: "3.2.2"
   checkout jnethack
   merge minor
   commit id: "1.0.6"
   commit id: "1.0.6.1"
   commit id: "1.0.6.3"
   commit id: "1.0.7"
   commit id: "1.1.0"
   commit id: "1.1.1"
   commit id: "1.1.2"
   commit id: "1.1.3"
   checkout minor
   commit id: "3.2.3"
   checkout jnethack
   merge minor
   commit id: "1.1.4"
   commit id: "1.1.5"
   checkout major
   commit id: "3.3"
   checkout minor
   merge major
   commit id: "3.3.0"
   checkout jnethack
   merge minor
   commit id: "1.2.0α"
   commit id: "1.2.0β"
   checkout minor
   commit id: "3.3.1"
   checkout major
   commit id: "3.4"
   checkout minor
   merge major
   commit id: "3.4.0"
   checkout jnethack
   merge minor
   commit id: "3.4.0-0.1"
   commit id: "3.4.0-0.2"
   commit id: "3.4.0-0.3"
   commit id: "3.4.0-0.4"
   commit id: "3.4.0-0.5"
   commit id: "3.4.0-0.6"
   commit id: "3.4.0-0.7"
   commit id: "3.4.0-0.8"
   commit id: "3.4.0-0.9"
   commit id: "3.4.0-0.10"
   checkout minor
   commit id: "3.4.1"
   checkout jnethack
   merge minor
   commit id: "3.4.1-0.1"
   commit id: "3.4.1-0.2"
   commit id: "3.4.1-0.3"
   commit id: "3.4.1-0.4"
   checkout minor
   commit id: "3.4.2"
   checkout jnethack
   merge minor
   commit id: "3.4.2-0.1"
   commit id: "3.4.2-0.2"
   checkout minor
   commit id: "3.4.3"
   checkout jnethack
   merge minor
   commit id: "3.4.3-0.1"
   commit id: "3.4.3-0.2"
   commit id: "3.4.3-0.3"
   commit id: "3.4.3-0.4"
   commit id: "3.4.3-0.5"
   commit id: "3.4.3-0.6"
   commit id: "3.4.3-0.7"
   commit id: "3.4.3-0.8"
   commit id: "3.4.3-0.9"
   commit id: "3.4.3-0.10"
   commit id: "3.4.3-0.11"
```



[jnethack-1.0.3.gz](https://github.com/user-attachments/files/30466002/jnethack-1.0.3.gz)

[jnethack-1.0.5.4.1.gz](https://github.com/user-attachments/files/30466038/jnethack-1.0.5.4.1.gz)

[jnethack-1.1.5-nethack-3.2.3.patch.gz](https://github.com/user-attachments/files/30466166/jnethack-1.1.5-nethack-3.2.3.patch.gz)


[jnethack-3.4.3-0.11.diff.gz](https://github.com/user-attachments/files/30464901/jnethack-3.4.3-0.11.diff.gz)

https://ftp.jaist.ac.jp/pub/osdn.net/jnethack/58545/

[issei.ps.gz](https://github.com/user-attachments/files/30530922/issei.ps.gz)

[issei.pdf](https://github.com/user-attachments/files/30530906/issei.pdf)

