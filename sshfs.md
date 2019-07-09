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

### user追加
```
sudo useradd yoichi.yamakawa
sudo passwd yoichi.yamakawa
cd  /home
sudo mkdir yoichi.yamakawa
sudo chown yoichi.yamakawa:yoichi.yamakawa ./yoichi.yamakawa

sshfs -i  yoichi.yamakawa@35.203.178.53:/home/yoichi.yamakawa/molecular/ .  -o IdentityFile=＜秘密鍵パス＞
```

```
sshfs  kenichi.matsui@10.138.0.18:/home/kenichi.matsui/work/molecular/share/ .  -o IdentityFile=~/key/google_compute_engine 
```