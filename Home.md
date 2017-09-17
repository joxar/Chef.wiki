# Chef Soloのインストール
## ゲスト側でオムニバスインストーラーを使ってChefをインストール
```
curl -L https://Ww.opscode.com/chef/install.sh | sudo bash
# 確認
chef-solo -v
```

chefDKのインストール
```
wget https://opscode-omnibus-packages.s3.amazonaws.com/el/6/x86_64/chefdk-0.7.0-1.el6.x86_64.rpm
rpm -ivh chefdk-0.7.0-1.el6.x86_64.rpm
```

## ゲスト側でクックブック作成
```
chef generate cookbook hello
```

## レシピ編集
```
sudo vi /var/chef/cookbooks/heUo/recipes/default・rb
```

## サーバーモニタリングツール dstat
```
sudo chef generate cookbook dstat
```

## 複数用意
```
sudo chef-solo -o hello,dstat
```

## rpm　による　dstat　のインストール確認
```
rpm -q dstat
```

# knife-solo
## インストール
```
gem install knife-solo
```

