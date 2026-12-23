![DogeCash Explorer repository](assets/dogecash-wallet-staking-proof-of-stake-desktop-app-banner.png)

# DogeCash Explorer

An open-source JavaScript block explorer for the DOGEC network, built with Node.js, MongoDB and Yarn.

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


> The downloads above are the companion DogeCash Wallet desktop app; this repository contains the JavaScript block explorer for the DOGEC chain.

## What this repository does

The dogecash-explorer repository holds a self-hosted block explorer for the DOGEC network. It stores blocks, transactions, addresses, peers, masternodes and rich-list data in MongoDB, gathers that data from a DogeCash node, and serves it through a web front end and a REST API. The application has two halves: a React client in the client folder that renders the explorer pages, and an Express server in the server folder that answers API requests from the database. Cron scripts in the cron folder keep the database current by syncing blocks and transactions, refreshing the masternode list, collecting peer information, calculating the rich list and updating coin data. The explorer is useful while a local wallet is still syncing, because it reads the main chain directly instead of waiting for the desktop wallet.

The front end keeps the explorer pages fast by reading only from the database. The server exposes public routes for blocks, transactions, addresses, peers, masternodes and rich-list entries, and each route reads from MongoDB rather than from the node. That split lets one database serve many page views while the cron tasks decide when new chain data lands.

## Who uses it

Block explorer operators run this repository to publish a public or private DOGEC explorer. Wallet users read the explorer to confirm a transaction ID, check a receiving address or compare block height while their wallet syncs. Developers use the REST endpoints and the database layout to build dashboards, rich-list reports and monitoring tools around the DOGEC network. The explorer pairs with the DogeCash daemon from the companion wallet repository, which provides the chain data through RPC, and with the api-server repository, which serves similar chain data in a smaller Python service.

## Setup

The explorer needs Git, MongoDB, Node.js and Yarn, plus a running DogeCash daemon that stays in sync with the network.

1. Install MongoDB, Node.js and Yarn and confirm each tool runs on the machine.
2. Start the DogeCash daemon and let it sync with the DOGEC network. The helper script script/dogecashd_setup.sh prepares a daemon with RPC credentials.
3. Install the packages with Yarn in the explorer folder.
4. Copy config.template.js to config.js for the server and enter the database and node settings.
5. Run the cron tasks to fill the database, in the order coin, masternode, peer, block and rich.
6. Build the web front end and start the API and web processes.

Keep two separate configuration files: one on the server with the database credentials, and one for any machine that builds the web front end, so database details never reach the browser bundle. The cron scripts read the path to the local DogeCash node, so update that path before scheduling them. The repository test commands cover the client tests and the server RPC, database and endpoint tests.

## Cron tasks and data flow

The database stays current through five cron tasks that run on a schedule. The coin task refreshes coin data such as price and supply, the masternode task rewrites the masternode list with the newest information, the peer task gathers the peer list and looks up geographic information, the block task syncs blocks and transactions into the database, and the rich task generates the rich list from the stored balances. Running the tasks once by hand in that order fills the database before the schedule starts, so the first page load shows complete data. The task scripts read the path to the local DogeCash node, so an operator updates that path before adding the entries to the crontab. Each task writes its own log file, which makes a stalled sync easy to trace.

## Contents

- **client/** holds the React front end and its routes and state reducers.
- **server/** holds the Express REST API and route definitions.
- **cron/** holds the scheduled tasks for blocks, peers, masternodes, rich list and coin data.
- **lib/**, **model/** and **script/** hold shared helpers, database models and setup scripts.
- **public/** holds the built front end that the web process serves.
- **test/server/** holds the server tests for RPC, database and endpoints.
- **config.template.js** is the configuration template for the server and the front end.
- **package.json** and **yarn.lock** record the dependencies and their locked versions.
- **tmp/** holds the log files written by the cron tasks.
- **.babelrc** and **webpack.config.js** configure the front-end build.

## Documentation and license

The node that feeds the explorer comes from the [latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest) on the [DogeCash Wallet main repository](https://github.com/dogec-project/dogecash-wallet). The Python data service on the same account lives in the [DogeCash API Server repository](https://github.com/dogec-project/api-server). The explorer is free, open source and released under the MIT license.
