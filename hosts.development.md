02_backend Ansible用のhostsファイル。

```
[sites]
dev.wadb.app
[web]
dev.wadb.app

[all:vars]
deployer=ubuntu
site_name=dev.api.web-app-deploy-basic.sora-corporation.tokyo
rails_env=development
rails_master_key=a06f47b4d22aaf736a4f96ebbbd7b517
database_url='postgresql://[Lightsailデータベースで発行されたユーザー名]:[Lightsailデータベースで発行されたパスワード]@[Lightsailデータベースで発行されたホスト名]:5432/sample_app_development'
allowed_origins=dev.api.web-app-deploy-basic.sora-corporation.tokyo
```