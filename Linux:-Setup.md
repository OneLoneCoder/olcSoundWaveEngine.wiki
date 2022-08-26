### Linux: Arch and related distributions

```bash
[user@is_awesome ~]$ sudo pacman -Sy base-devel libpulse
```

### Linux: Debian, Ubuntu, and related distributions**

```bash
[user@is_awesome ~]$ sudo apt update
[user@is_awesome ~]$ sudo apt install build-essential libpulse-dev
```
**At this point, regardless of distribution, we assume you have the required software installed.**

```bash
[user@is_awesome MySoundProject]$ g++ olcSoundWaveEngineExample.cpp -o olcSoundWaveEngineExample -lpulse -lpulse-simple -std=c++17
```
