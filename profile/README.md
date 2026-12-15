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
| [**resolvena-wordpress**](https://github.com/Resolvena/resolvena-wordpress) | The WordPress plugin, WooCommerce included: one button connects the site, signed-in customers are introduced with proof, and the agent can find a customer's order | [Latest release](https://github.com/Resolvena/resolvena-wordpress/releases/latest) → Plugins → Upload |
| [**resolvena-laravel**](https://github.com/Resolvena/resolvena-laravel) | The Laravel package: one Blade component, `<x-resolvena />`, with the signed-in user introduced with proof | `composer require resolvena/laravel`¹ |
| [**resolvena-react-native**](https://github.com/Resolvena/resolvena-react-native) | The messenger inside a React Native or Expo app, over `react-native-webview` | `npm i @resolvena/react-native`¹ |
| [**resolvena-flutter**](https://github.com/Resolvena/resolvena-flutter) | The messenger inside a Flutter app, full screen, over `webview_flutter` | `flutter pub add resolvena_flutter`¹ |

¹ First release on Packagist, npm and pub.dev is on its way. Until then, install from the repository.

Don't use a bundler? The script tag from _Settings → Install_ in your workspace works everywhere; every package here is a typed wrapper over exactly that tag.

## For contributors

Each repository has its own `CONTRIBUTING.md`. The short version is the same everywhere: a bug fix comes with the test that would have caught it, and a change users can feel is named in the changelog.

Security problems go to **info@resolvena.com**, never to a public issue.

<p align="center"><sub>MIT for the SDKs · GPL-2.0-or-later for the WordPress plugin · © Resolvena</sub></p>
