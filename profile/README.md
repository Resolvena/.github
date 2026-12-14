<p align="center">
  <img src="resolvena-icon.svg" width="80" alt="">
</p>

<h1 align="center">Resolvena</h1>

<p align="center">
  An AI customer support agent for online stores.<br>
  It learns your website, looks up real orders in your store and answers in seconds, with a human one click away.
</p>

<p align="center">
  <a href="https://resolvena.com">resolvena.com</a> ·
  <a href="https://resolvena.com/docs">Docs</a> ·
  <a href="mailto:info@resolvena.com">info@resolvena.com</a>
</p>

---

This organization holds everything that runs on **your** site, app or server. The service itself (the agent, the inbox, the knowledge) is [resolvena.com](https://resolvena.com); these repositories are how it gets onto the page.

| Repository | What it is | Install |
| --- | --- | --- |
| [**resolvena-js**](https://github.com/Resolvena/resolvena-js) | The JavaScript SDK: [`@resolvena/messenger`](https://www.npmjs.com/package/@resolvena/messenger) for any site, with [`@resolvena/react`](https://www.npmjs.com/package/@resolvena/react) (React and Next.js), [`@resolvena/vue`](https://www.npmjs.com/package/@resolvena/vue) and [`@resolvena/nuxt`](https://www.npmjs.com/package/@resolvena/nuxt) | `npm i @resolvena/messenger` |

Don't use a bundler? The script tag from _Settings → Install_ in your workspace works everywhere; every package here is a typed wrapper over exactly that tag.

**On the way**: a WordPress plugin with WooCommerce, a Laravel package, and Flutter / React Native wrappers for the messenger.

## For contributors

Each repository has its own `CONTRIBUTING.md`. The short version is the same everywhere: a bug fix comes with the test that would have caught it, and a change users can feel is named in the changelog.

Security problems go to **info@resolvena.com**, never to a public issue.

<p align="center"><sub>MIT for the SDKs · © Resolvena</sub></p>
