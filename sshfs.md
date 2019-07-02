https://hackers-high.com/linux/easy-ssh-publickey-authentication/#i-4

#### 公開鍵の登録
```
cd ~/.ssh

#公開鍵を authorized_keys に追記する
cat id_rsa.pub >> authorized_keys

#パーミッションの変更
chmod 600 authorized_keys

#登録済みの公開鍵ファイルは削除してOK
rm -f id_rsa.pub
```

#### アクセス
```
sudo apt-get install sshfs
cd ~/work/share
sshfs kenichi.matsui@34.73.49.77:/kaggle/microsoft-malware-prediction/ .
```