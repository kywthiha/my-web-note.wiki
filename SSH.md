```bash

SSH
///$ ssh-keygen -t rsa -b 4096 -C "nyeinhsu.wai@mm-digital-solutions.com"
///to generate ssh key
ssh-keygen -t rsa -b 2048 -m PEM
(db raver န
မ
ဆ
ssh-keygen န
ရ
)

.ssh folder ရ
, မ
တ
ရ
င

sudo mkdir /home/user_name/sshfolder
sudo cp /home/user_name/.ssh/* /home/user_name/sshfolder/
VM instance ထ
ဝင
edit လ
ပ
,ssh key
နရ
မ
က
ယ
pub key ထ

ိdbraver မ
new connection ယ

-> mysql သ

-> network setting မ

-> use ssh tunnel သ

ွGeneral tab မ
server host : localhost
port : 3306
db: dn_name (server က name)
user name : server က user name
password : server က password

ssh network setting
host/IP :
port : 22 (awalys 22)
user name : ssh user name
authorization method မ

public key
ရ
-> private key က
ထည

test connection လ
ပ
ya yin finish

```