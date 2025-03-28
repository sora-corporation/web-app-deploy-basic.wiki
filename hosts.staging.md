02_backend Ansible用のhostsファイル。

```
[sites]
dev.wadb.app

[all:vars]
deployer=ubuntu
site_name=[ドメイン名]
rails_env=staging
rails_master_key=a06f47b4d22aaf736a4f96ebbbd7b517
database_url='postgresql://[Lightsailデータベースで発行されたユーザー名]:[Lightsailデータベースで発行されたパスワードをBase64エンコードした文字列]@[Lightsailデータベースで発行されたホスト名]:5432/sample_app'
allowed_origins=[フロントエンドのドメイン名。ない場合は空で良い]
```