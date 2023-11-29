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
  ([docs](https://github.com/turkerdev/fastify-type-provider-zod/tree/main#how-to-use-together-with-fastifyswagger)を見ると`transform`というところがzodをjson schemaに変換してくれている)
  そのため、exampleを追加することができない
  なぜかというとexampleはjson schemaに追加する要素なので
```ts
export const registerSchema: FastifySchema = {
  body: {
    type: 'object',
	  properties: {
	    username: { type: 'string' },
	    password: { type: 'string' },
	  },
  },
  response: {
    200: authResultSchema,
    409: {
      type: 'object',
	  properties: {
	    name: { type: 'string' },
	    message: { type: 'string' },
	    statusCode: { type: 'number' },
	  },
      example: {
        name: 'UserExistsError',
        message: 'User already exists',
        statusCode: 409,
      },
    },
  },
}
```
このような形にならないとswaggerに表示されない

だが、現在`fastify-type-provider-zod`ライブラリを使っているので、
```ts
export const registerSchema: FastifySchema = {
  body: {
    z.object({
	    username: z.string(),
	    password: z.string(),
    })
  },
  response: {
    200: authResultSchema,
    409: {
	      z.object({
			name: z.string(),
			message: z.string(),
			statusCode: z.number(),
	      })
	  },
	  // exampleはjson schemaなので、使えない
      example: {
        name: 'UserExistsError',
        message: 'User already exists',
        statusCode: 409,
      },
    },
  },
}
```
exampleはzodではないためswaggerに表示されない

下記のようなメソッドがあればいけると思うが存在しない
なので動きはある(https://github.com/colinhacks/zod/pull/2549)
```ts
z.object({}).example()
```
根拠はdescribeがswaggerに反映されることを確認
```ts
const healthcheckSchema: FastifySchema = {
  response: {
    200: z.object({
      status: z.boolean()
    }).describe('Healthy'),　
    // "description":"Healthy"がswaggerに反映
  },
};
```

色々調べて結局`fastify-type-provider-zod`のtransformはやめることにしました。
下記のライブラリもzodをjson schemaに変換しやすいと思うが
https://github.com/anatine/zod-plugins/tree/main/packages/zod-openapi
広く使われている`zod-to-json-schema`を使うことにした。

zod-to-json-schema入れる前後比較
before
```ts
export const AuthBody = z.object({  
  username: z.string(),  
  email: z  .string().email(),  
  password: z.string(),  
})

const AuthResult = z.object({  
  tokens: TokensSchema,  
  user: UserSchema,  
})

export const registerSchema = routeSchema({  
  tags: ['auth'],  
  body: AuthBody,  
  response: {  
    200: AuthResult,  
    409: {  
      ...appErrorSchema,  
    },  
  },  
})
```

after（`fastify-type-provider-zod`のtransformをやめる、`zod-to-json-schema`使う）
```ts
import { zodToJsonSchema } from 'zod-to-json-schema'

export const AuthBody = z.object({  
  username: z.string(),  
  email: z  .string().email(),  
  password: z.string(),  
})
const AuthBodySchema = zodToJsonSchema(AuthBody)

const AuthResult = z.object({  
  tokens: TokensSchema,  
  user: UserSchema,  
})
const AuthResultSchema = zodToJsonSchema(AuthResult)

export const registerSchema = routeSchema({  
  tags: ['auth'],  
  body: AuthBodySchema,  
  response: {  
    200: AuthResultSchema,  
    409: {  
      ...appErrorResponseSchema,
      // exampleも使えるようになる
      example: {  
        name: 'UserExistsError',  
        message: 'User already exists',  
        statusCode: 409,  
      },  
    },  
  },  
})
```
schema変数を追加することになったけど、そこまで複雑ではないのでこのようにすることを決める

<p align='center'>
    <img src="https://hyungwonjin.github.io//assets/img/zod-swagger.png" />
</p>