# share-term

Same live terminal on two PCs on the same LAN.
Not AnyDesk — SSH + tmux. Both of you type in one session, or you hand it off.

Authorized use only. Your machine, your friend, same network.

## Install

On **your** PC (the host):

```bash
sudo apt install -y openssh-server tmux
sudo systemctl enable --now ssh

curl -fsSL https://raw.githubusercontent.com/vantl0/share-term/main/share-term -o ~/share-term
chmod +x ~/share-term
```

Friend only needs `ssh`.

## Use

**You start it**

```bash
~/share-term start
```

It prints something like:

```text
ssh you@192.168.1.23
tmux attach -t desk
```

Send that to your friend.

| What you want | What to do |
|:---|:---|
| Both of you in the same terminal | He runs the two commands. You stay attached. |
| Only him | After he attaches, you press `Ctrl-b` then `d`. Session keeps running on your PC. |
| He only watches | He runs `tmux attach -t desk -r` |
| Stop sharing | `~/share-term stop` |

## First SSH login

Friend will be asked for **your Linux password** unless you add his key:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys   # paste his id_rsa.pub / id_ed25519.pub
chmod 600 ~/.ssh/authorized_keys
```

## Notes

- Same Wi-Fi / LAN. This does not punch through the internet.
- Work *inside* the shared session. A terminal you already opened outside tmux cannot be hijacked cleanly.
- Detach is `Ctrl-b` then `d`. The programs keep running.
- Kill it when you are done. Do not leave SSH open on a public network.
