- ts-node-esmがなぜか効かなくてtsxというライブラリを導入
  ts-node-esmを使うとtsファイルを実行できないというエラーが出る
  それで簡単にesmを実行できるtsxというライブラリを使う
  nodemonを使わなくてもwatch機能が使えて便利だった
  https://www.npmjs.com/package/tsx?activeTab=readme
  
  なぜESM[[CommonJS & ECMAScript]]
  
  https://velog.io/@eunbinn/commonjs-is-hurting-javascript
  English:https://deno.com/blog/commonjs-is-hurting-javascript
  
- fastifyにzodとfastify-type-provider-zodライブラリを入れる
- さらに https://fastify.dev/docs/latest/Reference/Type-Providers/#type-definition-of-fastifyinstance--typeprovider

    このページを参考してルータのschemaとreq, resが実際のものと違うとエラーが発生するようにする
- error handling処理を加える
- src/main.tsにserErrorHandlerを使って下記のように書くと
```ts
server.setErrorHandler((error, request, reply) => {
  reply.statusCode = error.statusCode ?? 500
  if (error instanceof AppError) {
    return {
      name: error.name,
      message: error.message,
      statusCode: error.statusCode,
    }
  }
  console.log({ name: error.name })
  return error
})
```
<p align='center'>
    <img src="https://i.imgur.com/Xz8B1lS.png" width="800"/>
</p>   
postmanにエラー表示を指定した形にすることができる