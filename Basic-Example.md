## Some Background

Notice that the following properties are mandatory, but are not required - if you would not supply them then the `nestjs-auth0-oidc` will try to look for them in the environment variables: `secret`, `baseURL`, `clientID` and `issuerBaseURL`.
For more details, you can browse the 'examples' section under [Auth0 official GitHub repository](https://github.com/auth0/express-openid-connect/blob/master/EXAMPLES.md#1-basic-setup)

It's also important to notice that once you are applying the middleware, all the routes in your application will be protected - unless you would pass the property `authRequired` with a false value (and then you will have to use guards where you want the routes to be protected, you can see it in the next example)

## Let's start!

Let's start by looking at the `AppModule`; As you can see you need to import `Auth0OpenidConnectModule` from `nestjs-auth0-oidc` package, and call the register method. Thus, you can pass the relevant options to the SDK.
The `register` method receives the same interface as the `express-openid-connect` package receives which is the `ConfigParams` interface (`express-openid-connect` includes some types in, see `index.d.ts` file).

**`app.module.ts`:**

```typescript
import { Module } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { Auth0OpenidConnectModule } from 'nestjs-auth0-oidc';
import { AppController } from './app.controller';

@Module({
  imports: [
    Auth0OpenidConnectModule.register({
      idpLogout: true,
    }),
  ],
  controllers: [AppController],
})
class AppModule {}
```

---

The controller part in the particular example is pretty simple, the only thing we are trying to show here is that you can use the `@InjectOidcCtx()` decorator that actually injects the `req.oidc` object. As you can see we are using the `RequestContext` interface that is imported from the `express-openid-connect` package. Then, we can simply use the `user` property from that `req.oidc` object.

**`app.controller.ts`:**

```typescript
import { Controller, Get } from '@nestjs/common';
import { RequestContext } from 'express-openid-connect';
import { InjectOidcCtx } from 'nestjs-auth0-oidc';

@Controller('/')
class AppController {
  public constructor(@InjectOidcCtx() private readonly oidc: RequestContext) {}

  @Get('/')
  public sayHello() {
    return `hello ${this.oidc.user.sub}`;
  }
}
```

___

The last part of the example is the `main.ts` file which includes a function that bootstraps the application. As you can see in the following file, we are using the `setupOidcAuth` function here; This function wraps the application with the `auth()` middleware from the original SDK as well as injecting the options we have supplied in the `register method when we initialized the module.

**`main.ts`:**

```typescript
import { NestFactory } from '@nestjs/core';
import { setupOidcAuth } from 'nestjs-auth0-oidc';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  setupOidcAuth(app);

  await app.listen(3000);
}

bootstrap();
```

## What did we get in this example?

* Every route of the application will require authentication.
* If a user tries to access a resource without being authenticated, the application will redirect the user to login. After completion, the user is redirected back to the resource.
* The middleware will create `/login` and `/logout` `GET` routes.

You can easily run this example by hitting
```bash
$ npm run example -- basic
```