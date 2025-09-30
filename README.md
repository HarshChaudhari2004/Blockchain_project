# 🚀 Toddy – Blockchain To-do List DApp

A simple decentralized To-Do List application built using Solidity, Web3.js, Ganache, and MetaMask.

---

## ✅ Prerequisites

* MetaMask extension installed in your browser
* [Ganache](https://trufflesuite.com/ganache/) (Local Ethereum Blockchain)
* [Remix IDE](https://remix.ethereum.org)
* Live Server extension (for running HTML locally)

---

## 🔧 How to Run This Project

Follow these steps to set up, compile, deploy, and connect the smart contract with the frontend.

---

### 📄 Smart Contract Setup

1. Open [Remix IDE](https://remix.ethereum.org).
2. In the `contracts/` folder, create a new file named `bloc.sol`.
3. Paste your smart contract code into `bloc.sol`. (Use Solidity version **0.8.0**)
4. In the left sidebar, go to **Solidity Compiler**:

   * Select **version 0.8.0**.
   * Click **Compile bloc.sol**.

---

### 🦊 MetaMask + Ganache Configuration

5. Install **MetaMask** browser extension if you haven't already.
6. Open **Ganache** and click on **Quickstart Ethereum**.
7. Copy the **Private Key** of the **first account**:

   * Click the **key icon 🔑** on the account card.
8. Open MetaMask:

   * Click on profile icon → **Import Account**
   * Paste the private key from Ganache and import.

---

### 🌐 Add Custom Network in MetaMask

9. In MetaMask, go to **Settings → Networks → Add a network manually**:

   * **Network Name:** Ganache Local
   * **RPC URL:** `http://127.0.0.1:7545`
   * **Chain ID:** `1337` (or as shown in Ganache)
   * **Currency Symbol:** ETH
   * Save the network.

---

### 🛠 Deploy Contract to Local Blockchain

10. Go back to Remix IDE:

    * Under **Deploy & Run Transactions**, change **Environment** to:

      * **Injected Provider - MetaMask**
    * Approve connection in MetaMask if prompted.
11. Click **Deploy**.

---

### 🧩 Set up Frontend Configuration

12. In Remix, under **Solidity Compiler**, click the **ABI copy button**.

    * Open `js/config.js` in your project.
    * Paste the ABI as the value of `contractABI`.

    ```js
    let contractABI = [ /* pasted ABI here */ ];
    ```

13. In Remix, under **Deployed Contracts**, copy the **contract address**.

    * Paste it as the value of `contractAddress` in `config.js`.

    ```js
    let contractAddress = '0xYourContractAddressHere';
    ```

---

### 🚀 Launch the DApp

14. Open your `index.html` file using **Live Server** (right-click → Open with Live Server).

15. 🎉 **Your project is now live and ready to use!**

---

## 📸 Screenshot

> *(Add a screenshot of the DApp interface here if you have one.)*

---

## 🧠 Built With

* [Solidity](https://soliditylang.org/)
* [Remix IDE](https://remix.ethereum.org/)
* [Web3.js](https://web3js.readthedocs.io/)
* [Ganache](https://trufflesuite.com/ganache/)
* [MetaMask](https://metamask.io/)
* [Bootstrap 4](https://getbootstrap.com/)
* HTML, CSS, and JavaScript

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

