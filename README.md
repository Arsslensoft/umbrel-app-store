# Klavidor app store for Umbrel

An [Umbrel](https://umbrel.com) community app store with one app: [Klavidor Server](https://github.com/Arsslensoft/Klavidor-Server), the self-hosted, end-to-end encrypted server and web vault for the Klavidor password manager and authenticator.

It needs umbrelOS 2.0 or later, because Klavidor works only over HTTPS.

## Install

1. In umbrelOS, open the **App Store**, then the menu at the top right, then **Community App Stores**.
2. Add `https://github.com/Arsslensoft/umbrel-app-store`.
3. Open the Klavidor store and install **Klavidor Server**.
4. If you will use your own `https://` address, set it as `KEMLOCK_DOMAIN` in the app's settings before you create accounts. A later change signs every device out.
5. Open the app. The setup page asks for a one-time code, which is in the app's logs.

Back up the file `server.key` apart from the rest of the data. If it is lost, people can't sign in any more.

The project has had no independent security audit yet, and parts of its code are written with AI tools.
