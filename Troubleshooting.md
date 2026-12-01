## The Activity does not open

Check that the correct Discord application maps to your HTTPS deployment, then
open it in the Discord client where the problem occurs. Follow the
[Discord setup guide](https://ludicord.extra.codes/docs/discord-setup/) to check
the mapping and supported platforms.

## Sign-in or networking fails

Run these commands from your project directory.

```sh
npx ludicord info --check
npx ludicord routes
npm run build
```

The setup check is available in 4.2.3 and later. It checks local configuration.
Use a real Discord launch to verify authentication, proxy routing, and a
WebSocket reconnect. See the
[troubleshooting guide](https://ludicord.extra.codes/docs/troubleshooting/)
for common failures.

If the issue persists, include your Ludicord version, Discord client, steps
to reproduce, and sanitized errors. Use the
[Discord deployment issue form](https://github.com/mrcholer/ludicord/issues/new?template=deployment.yml).
For vulnerabilities follow the
[private reporting instructions](https://github.com/mrcholer/ludicord/blob/main/SECURITY.md).
