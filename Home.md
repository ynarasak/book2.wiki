# ログインするための方法について
## GitからClient IDとSecreteKeyを取得
Settings -> Oauth Application -> Developer applications -> Register new application

## 
.env に以下を追記
GITHUB_KEY=#{GithubのClient ID}
GITHUB_SECRRET=#{GithubのClient Secrete}
