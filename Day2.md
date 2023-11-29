- jsonwebtokenライブラリを使ってtoken機能実装
  jwtのsignとverifyをドキュメント通りに書いたけど、何かもっと調べる必要がある
- UserService.tsファイルでgenerateToken関数を実装してその中promiseが二つあってそれをcopilotでPromise.allにリファクタリングする
下記のコードを
before
```ts
  async generateToken(userId: string, username: string) {
    const accessToken = await generateToken({
      type: 'access_token',
      userId,
      tokenId: 1,
      username,
    })
    const refreshToken = await generateToken({
      type: 'refresh_token',
      tokenId: 1,
      rotationCounter: 1,
    })
    return { accessToken, refreshToken }
  }
```
// refactor above code with Promise.allというコメントでリファクタリングしてもらう
after
```ts
 async generateToken(userId: string, username: string) {
    // refactor above code with Promise.all
    const [accessToken, refreshToken] = await Promise.all([
      generateToken({
        type: 'access_token',
        userId,
        tokenId: 1,
        username,
      }),
      generateToken({
        type: 'refresh_token',
        tokenId: 1,
        rotationCounter: 1,
      }),
    ])
```

- fastify-type-provider-zodライブラリがswaggerを作成する時にexampleを提供していないことがわかる
  zodを使ってschemaに入れるとライブラリが自動でjson schemaに変換してswaggerを作ってくれるようだ
  swaggerOptionsを作成する時に