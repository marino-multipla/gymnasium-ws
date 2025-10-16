![Logo](resources/gymnasium-logo.png)
# gymnasium ws

**The repository is used to work with Gymnasium**
- https://gymnasium.farama.org/index.html
- https://github.com/Farama-Foundation/Gymnasium

## Env Setup
```
conda create --name gymnasium_ws python=3.10
conda activate gymnasium_ws
pip install "gymnasium[all]"
```
If you get error: command 'swig' failed: No such file or directory
```
sudo apt update
sudo apt install swig
pip install "gymnasium[all]"
```

## Other Utils commands
✅ 1. Check Disk Usage with df
```
df -h
```
✅ 2. Check Disk Usage of a Directory with du
```
du -h --max-depth=1 ~
```
✅ 3. Check Available Space with lsblk
This shows block devices (disks/partitions):
```
lsblk -f
```