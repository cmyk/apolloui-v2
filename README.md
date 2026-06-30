> ## 🍴 Community fork — adds BIP-110 (UASF)
>
> Frontend fork of [jstefanop/apolloui-v2](https://github.com/jstefanop/apolloui-v2). Adds the
> **"Bitcoin Knots 29.3 +BIP-110 (UASF)"** option to the node-software selector. Pairs with the backend
> fork **[cmyk/apolloapi-v2](https://github.com/cmyk/apolloapi-v2)** — see its
> [`BIP110-FORK.md`](https://github.com/cmyk/apolloapi-v2/blob/main/BIP110-FORK.md) for setup, provenance, and risks.
>
> *Everything below is the original upstream README.*

---

This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

Apollo Web OS 2.0 

This web app runs the Apollo Full Node system and miner with solo mode functionality

It is designed to work with our pre-built ubuntu based OS system running on our aarch64 
controller, but should work out of the box with minimal changes for any aarch64 based debian 
linux system. 

Simply run below command to install this backend api as well as the front end ui

curl -o- https://raw.githubusercontent.com/jstefanop/apolloapi-v2/dev/backend/install-v2 | sudo bash


Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.