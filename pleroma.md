## 証明書更新

pleromaユーザで以下を行う.

`sudo certbot`

終わり

自動更新がなんかうまくいかんのでこんなことになってる...

## Pleromaアップデート

[Updating your instance · Wiki · Pleroma / pleroma](https://git.pleroma.social/pleroma/pleroma/wikis/Updating%20your%20instance#fnref1)

    sudo systemctl stop pleroma.service
    cd ~/pleroma/
    git pull
    MIX_ENV=prod mix ecto.migrate