# AWS Cognito User Poolの作成方法

1. https://{{ region }}.console.aws.amazon.com/cognito/users/ にアクセスする。
2. 左上にある、「Create a user pool」をクリックする。
3. 「Pool name」に適当な名前を入れる（ここではline-sc-tokyo-d）。
4. 「Review default」の方を選択する。
5. 左横の「Attributes」を選択し、追加の設定を入れていく。
  - 「Also allow sign in with verified email address」にチェックを入れる。
6. 左横の「Policies」を選択し、追加の選択を入れていく。
  - 「Require numbers」から「Require lowercase letters」までチェックを外す。
    - 本来の運用ならダメだが、今回は割とどうでも良いから。
  - 「Only allow administrators to create users」を選択する。
    - ユーザ名の追加はサーバ側にも必要な設定があるため、サーバ側からのみ行えるほうが都合がいいため。
7. 左横の「Review」を選択する。
8. 下の「Create pool」を選択する。

# エンドポイントの露出方法

1. https://{{ region }}.console.aws.amazon.com/cognito/users/ にアクセスする。
2. Poolを選択する。
3. 左横の「App clients」を選択し、「Add an app client」を選択する。
4. 適切な設定をしていく。
  - 「App client name」に適当な名前を選択する（ここではline-sc-tokyo-d-client）。
  - 「Refresh token expiration (days)」に適当な期間を選択する（ここでは3）。
  - 「Generate client secret」のチェックを外す。
5. 「Create app client」を選択する。
6. このとき「App client id」が表示されるのでメモしておく。
7. 左横の「App client settings」を選択し、適切な設定をしていく。
  - 「Enabled Identity Providers」の「Cognito User Pool」を選択する。
  - 「Callback URL」に適切なURLを設定する（Androidアプリなら、アプリのURLを指定できるらしい）。
  - 「OAuth 2.0」の「Authorization code grant」と「email」, 「openid」を選択する。
8. 「Save changes」を選択する。
9. 左横の「Domain name」を選択し、適切な設定をしていく。
  - 「Domain prefix」に適当な名前を選択する（ここではline-sc-tokyo-d-client）。
10. 「Save changes」を選択する。

こうすると、https://{{ domain prefix }}.auth.{{ region }}.amazoncognito.com 配下にエンドポイントが露出する。

# JSON Web Tokenの取得方法

1. https://{{ domain }}/login?response_type=token&client_id={{ client id }}&redirect_uri={{ redirect uri }}にアクセスする。
2. 認証する。
3. 認証に成功すると、{{ redirect uri }}/#id_token={{ token }}&expires_in={{ expiration date }}&token_type=Bearerにリダイレクトする。

# JSON Web Tokenの検証方法

1. https://cognito-idp.{{ region }}.amazonaws.com/{{ userPoolId }}/.well-known/jwks.jsonを取得する。
