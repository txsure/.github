<div align="center">
  <picture>
    <source srcset="./assets/banner-dark.png" media="(prefers-color-scheme: dark)"/>
    <source srcset="./assets/banner-light.png" media="(prefers-color-scheme: light)"/>
    <img src="./assets/banner-light.png" alt="txsure"/>
  </picture>

  [![npm version](https://img.shields.io/npm/v/%40txsure%2Fsdk?style=flat&colorA=000000&colorB=000000&label=%40txsure%2Fsdk)](https://www.npmjs.com/package/@txsure/sdk)
  [![license](https://img.shields.io/badge/license-MIT-000000?style=flat&colorA=000000&colorB=000000)](https://github.com/txsure/txsure/blob/main/LICENSE)
  [![GitHub stars](https://img.shields.io/github/stars/txsure/txsure?style=flat&colorA=000000&colorB=000000)](https://github.com/txsure/txsure/stargazers)

  <p>
    <a href="https://txsure.org">Website</a>
    ·
    <a href="https://github.com/txsure/txsure">Repo</a>
    ·
    <a href="https://github.com/txsure/txsure/issues">Issues</a>
  </p>
</div>

## txsure

txsure is self-hosted payment verification for bank transfers. Your backend creates a session and redirects the payer to a hosted checkout page; they pay in their bank app or mobile wallet and submit the reference, txsure runs pluggable bank adapters where verification is available, you approve or reject from the dashboard or connected bots, and your server receives a signed webhook.

It never holds or moves money, runs no hosted cloud, and sends no telemetry. One Docker image, your database, your keys.

### Why txsure

In markets where people pay by bank transfer, every team rebuilds the same manual loop: show an account number, collect a transaction ref and screenshot, verify it by hand, and reconcile orders in chat threads. txsure turns that into a hosted checkout page, an enforced state machine, and signed webhooks—without handing your payment records to a third party. Built first for Ethiopia, designed to scale across Africa through pluggable adapters.
