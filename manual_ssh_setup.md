```bash
mkdir -p ./ssh-keys
chmod 700 ./ssh-keys
ssh-keygen -t rsa -b 4096 -C "ansible-service-deployment" -f ./ssh-keys/service_github
cat ./ssh-keys/service_github.pub
```

## Then in your GitHub repo:
- Go to Settings → Deploy keys
- Click Add deploy key
- Title: service-server
- Paste the public key
- ✅ Check Allow read access
- Save

## Then from local:
```bash
ssh <server_user>@<server_ip>

mkdir -p ~/.ssh
chmod 700 ~/.ssh
exit

scp ./ssh-keys/service_github <server_user>@<server_ip>:~/.ssh/
scp ./ssh-keys/service_github.pub <server_user>@<server_ip>:~/.ssh/

ssh <server_user>@<server_ip>
chmod 600 ~/.ssh/service_github
chmod 644 ~/.ssh/service_github.pub

nano ~/.ssh/config
```

Then add the following lines:
```bash
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/service_github
  IdentitiesOnly yes
```

```bash
chmod 600 ~/.ssh/config

ssh -T git@github.com
```
