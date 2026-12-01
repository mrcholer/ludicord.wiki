## Create a project

Use Node.js 20.19 or newer. Create an Activity, change into its directory, and
start the local development server.

```sh
npx create-ludicord-app@latest my-activity
cd my-activity
npm run dev
```

Follow the [Discord setup guide](https://ludicord.extra.codes/docs/discord-setup/)
to configure an application and map its Activity URL to your HTTPS deployment.
Use test credentials only in the appropriate server environment.

## Use the routing conventions

Add a `page.tsx` for a pathname, an `embed.tsx` for a screen owned by a page,
a `route.ts` for HTTP, and a `socket.ts` for WebSockets. The
[project structure guide](https://ludicord.extra.codes/docs/project-structure/)
has more examples.

Before deployment, run `npx ludicord info --check` on 4.2.3 or later and
`npm run build`. Open the Activity inside Discord to test the actual launch.
The [full-stack starter](https://github.com/mrcholer/ludicord/tree/main/examples/full-stack-starter)
shows authenticated HTTP and WebSocket routes in one application.
