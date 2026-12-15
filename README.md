# Vendure Qwik Storefront Starter️

> [!NOTE]
> This project is **community-maintained**. For a storefront starter maintained by the Vendure team, see the [Next.js Starter](https://github.com/vendure-ecommerce/nextjs-starter-vendure)

An e-commerce storefront for [Vendure](https://www.vendure.io) built with [Qwik](https://qwik.builder.io/) & [Qwik City](https://qwik.builder.io/qwikcity/overview).

👉 [qwik-storefront.vendure.io](https://qwik-storefront.vendure.io)

## Core Web Vitals

<br/>

![pagespeed.web.dev](docs/metrics.png)

<br/>

### 📑 [Guide: Spin up an e-commerce app in 60s with Vendure + Qwik](https://dev.to/prasmalla/in-2023-set-up-a-nodejs-e-commerce-app-in-1-minute-with-vendure-qwik-bl7)

## Features

- Cart ✅
- Checkout flow ✅
- Search facet filters ✅
- Login ✅
- Account creation ✅
- Customer account management ✅
- SPA-mode navigation ✅
- Set up GraphQL code generation ✅

**Contributions welcome!**

## Frequently Asked Questions

- [Can I deploy the application in different environment (e.g Netlify, Fastify, etc. etc)?](#can-i-host-the-application-in-my-environment-or-is-limited-to-cloudflare)
- [Why can I not reach my remote server?](#why-can-i-not-reach-my-remote-server)
- [Why does signup or login not work?](#why-does-signup-or-login-not-work)
- [What payment systems are supported?](#what-payment-systems-are-supported)

### Can I host the application in my environment or is limited to Cloudflare?

We are using Cloudflare, but there isn't a specific Cloudflare feature for this application.
If you want to deploy your application in a different environment, you can follow the [Qwik guide](https://qwik.builder.io/docs/deployments/#add-an-adapter) and customize the code base according to your needs.

### Why can I not reach my remote server?

When running the storefront make sure when in dev mode (ie: using vite) to attach it to the network by using `--host 0.0.0.0`
For example: `"start": "vite --open --mode ssr --port 80 --host 0.0.0.0",`

Also make sure your firewall allows traffic on your selected port.
For Ubuntu: `sudo ufw status` to see what is blocked or allowed.

### Why does signup or login not work?

https needs to be enabled, please confirm you are using ssl. You can use apache or nginx to forward ssl traffic to your selected port.

Make sure that your vendure instance is accessible and not being blocked by a firewall for example.

If you see a message on signup "Account registration is not supported by the demo Vendure instance. In order to use it, please connect to your own local / production instance." This is simply a static message, it is not doing any actual check. Simply remove this message. To connect to your vendure instance simply set the .env variables to point to your vendure setup.

### What payment systems are supported?

Currently Braintree and Stripe are supported on the frontend, but not currently Mollie.
For Braintree make sure to name your payment method in your vendure admin "braintree payment" and specifically code "braintree-payment".

## Development

Development mode uses [Vite's development server](https://vitejs.dev/). During development, the `dev` command will server-side render (SSR) the output.

```shell
pnpm start
```

> Note: during dev mode, Vite may request a significant number of `.js` files. This does not represent a Qwik production build.

## Preview

The preview command will create a production build of the client modules, a production build of `src/entry.preview.tsx`, and run a local server. The preview server is only for convenience to locally preview a production build, and it should not be used as a production server.

```shell
pnpm preview # or `yarn preview`
```

## Production

The production build will generate client and server modules by running both client and server build commands. Additionally, the build command will use Typescript to run a type check on the source code.

```shell
pnpm build # or `yarn build`
```

### i18n

The resulting language should match your browser language. You can also override the language by adding ?lang=es to the URL.

## Deployment

### Cloudflare Workers

This starter is configured for [Cloudflare Workers](https://developers.cloudflare.com/workers/) with [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) via `wrangler.toml`. It serves the Qwik SSR entrypoint from `./dist/_worker.js` alongside static assets in `./dist` (with `public/.assetsignore` excluding server-only files from asset uploads).

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/vendurehq/storefront-qwik-starter)

By default, `.env` connects to the read-only Vendure demo API (`https://readonlydemo.vendure.io`). To connect to your own Vendure instance, update the `VITE_VENDURE_*` variables in `.env` or your build environment variables.

To preview the production build locally in the Workers runtime:

```shell
pnpm build
pnpm serve
```

To deploy with the project’s Wrangler configuration:

```shell
pnpm exec wrangler login
pnpm build
pnpm run deploy
```

For account commands, install the latest [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) with `npm install --global cf@latest`. Run `cf auth login`, then `cf workers list` to see your Workers. Keep using Wrangler for this Qwik build: a static directory deployment skips the SSR Worker.

You can also connect your Git repository to [Cloudflare Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) for automatic deployments on push. For more details on running Qwik on Workers, see the [Qwik on Cloudflare Workers guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/more-web-frameworks/qwik/).

### Cloudflare Pages

Existing Cloudflare Pages adapters (`adapters/cloudflare-pages/vite.config.ts`, `src/entry.cloudflare-pages.tsx`, and `functions/[[path]].ts`) remain supported if you prefer deploying to [Cloudflare Pages](https://developers.cloudflare.com/pages/):

```shell
pnpm build
pnpm serve.pages  # preview locally with Wrangler Pages dev
pnpm deploy.pages # deploy ./dist to Cloudflare Pages
```

---

## Related

- [Vendure Docs](https://vendure.io/docs)
- [Vendure Github](https://github.com/vendure-ecommerce/vendure)
- [Vendure Discord](https://vendure.io/community)
- [Qwik Docs](https://qwik.builder.io/)
- [Qwik Github](https://github.com/BuilderIO/qwik)
- [@QwikDev](https://twitter.com/QwikDev)
- [Qwik Discord](https://qwik.builder.io/chat)
