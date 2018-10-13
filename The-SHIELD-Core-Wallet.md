![](https://git.shieldx.sh/IDontKnow/SHIELD_wallets_information/raw/master/imgs/corewallet.png)
<p>In this article, we go more in-depth about the SHIELD Core wallet. We detail how to send and receive SHIELD, how to switch from the Core wallet to another SHIELD wallet, about safely backing up your wallet, and more.</p>

**NOTE:** The **Turbo** wallet is essentially the same as the standard Core wallet, but has a faster start-up time, and is in beta.

1. [Send SHIELD](#send-shield)
2. [Receive SHIELD](#receive-shield)
3. [Wallet Backup](#wallet-backup)
4. [Changing Wallet Type](#changing-wallet-type)


<h2>Send SHIELD</h2>
![](https://git.shieldx.sh/IDontKnow/SHIELD_wallets_information/raw/master/imgs/sendcore.png)

To send SHIELD using the Core wallet, please choose the `Send` tab in the wallet, as shown above.

>>>
1. Fill in the `Pay to` field with your desired destination address.
2. (optional) If you plan to send future transactions to this address, and/or simply want to remember what a transaction was for, you can give the it a label so you can more easily identify it in your wallet history.
3. Fill in the `Amount` field with the number of SHIELD you want to send.
4. Press `Send` to send your coins across the network!
>>>

<h2>Receive SHIELD</h2>
![](https://git.shieldx.sh/IDontKnow/SHIELD_wallets_information/raw/master/imgs/receivecore.png)

You can receive SHIELD with the Core wallet in a few ways. You can give people your address directly, or you can make a QR code or URI link that others can use.

To begin, choose the `Receive` tab in the wallet, as shown above.

**Method A) Generate a receive address only**

>>>
1. (optional) You can fill in a label for your new address in the `Label` field. This is stored **locally** for your personal use (i.e. not transmitted across the network).
2. Choose `Request payment`.
3. Choose `Copy Address` to copy your new address to your clipboard, then hit `Close`.
>>>

**Method B) Generate payment URI/QR code**

>>>
1. (optional) You can fill in a label for this requested payment in the `Label` field. This is stored locally for your personal use, and is also shown to someone that scans the QR code, or uses the URI link.
2. (optional) You can choose an amount that you want to receive to your new address. This will be shown to someone that scans the QR code, or uses the URI link.
3. (optional) A message for your new address. This will be shown to someone that scans the QR code, or uses the URI link.
4. Choose `Request payment` to generate your QR and URI.
5. Choose `Copy URI` to paste and send someone your payment URI, or `Save Image...` to save the QR code for someone to scan later, then hit `Close`.
>>>

If you want to see all the receive addresses you've generated in the past, please choose `File > Receiving addresses` in the Menu bar.

<h2>Wallet Backup</h2>
![](https://git.shieldx.sh/IDontKnow/SHIELD_wallets_information/raw/master/imgs/backupcore.png)

**Keeping a backup of your wallet is very important!**

If you neglect to do this, you may lose your SHIELD if something unexpected ever happens.

>>>
1. (optional) It is recommended to encrypt your wallet with a password first, with `Settings > Encrypt Wallet...` in the Menu bar.
2. In the Menu bar, choose `File > Backup Wallet...`.
3. Choose a location to save your wallet backup.
>>>

Please don't share this file with anyone, and make sure to save it in a location you won't easily forget.

<h2>Changing Wallet Type</h2>

<h3>Switch to/from Webwallet</h3>

Core -> `Webwallet`:

>>>
1. Sign up for a Webwallet account [here](https://wallet.shieldx.sh/signup).
2. Log into your new account [here](https://wallet.shieldx.sh/login).
3. Create a Webwallet receiving address in the [Send/Receive tab](https://wallet.shieldx.sh/wallet).
4. Send your SHIELD from the Core wallet to your new Webwallet address [with the Send tab](#send-shield).
>>>

`Webwallet` -> Core:

>>>
1. Download the Core wallet [here](https://github.com/ShieldCoin/SHIELD/releases/tag/stable).
2. Run the Core wallet, and [generate a receive address](#receive-shield). You don't need to wait for sync to complete before doing this.
3. Send your SHIELD from the Webwallet to your Core wallet receive address.
4. If your Core wallet has not synced yet, you'll need to wait before your coins will be visible in your wallet. You can search for your transaction ID or Core wallet address on the [SHIELD Explorer](https://explorer.shieldx.sh/) to check the status of your transaction.
>>>

<h3>Switch to/from Electrum wallet</h3>

Core -> `Electrum`:

>>>
1. Download the Electrum wallet [here](https://github.com/ShieldCoin/SHIELD/releases/tag/electrum).
2. Create a new seed in the Electrum wallet.
3. [Send](#send-shield) your SHIELD from the Core wallet [to your new Electrum wallet](electrumwallet.md#receive-with-electrum).
>>>

`Electrum` -> Core:

>>>
1. Download the Core wallet [here](https://github.com/ShieldCoin/SHIELD/releases/tag/stable).
2. Run the Core wallet, and [generate a receive address](#receive-shield). You don't need to wait for sync to complete before doing this.
3. [Send](electrumwallet.md#send-from-electrum) your SHIELD from the Electrum wallet to your Core wallet receive address.
4. If your Core wallet has not synced yet, you'll need to wait before your coins will be visible in your wallet. You can search for your transaction ID or Core wallet address on the [SHIELD Explorer](https://explorer.shieldx.sh/) to check the status of your transaction.
>>>

<h3>Switch to/from Paper wallet</h3>

Core -> `Paper wallet`:

>>>
1. Create a Paper wallet [here](https://paper.shieldx.sh/).
2. Send your SHIELD to the Paper wallet address [with the Send tab](#send-shield).
>>>

`Paper wallet` -> Core:

>>>
1. Download the Core wallet [here](https://github.com/ShieldCoin/SHIELD/releases/tag/stable).
2. Find the private key string located on your Paper wallet sheet.
3. In the Core wallet Menu bar, choose `Help > Debug window`, and then choose the `Console` tab.
4. Type the command: `importprivkey KEY`, where `KEY` is the private key string. You should see a small window for `Rescanning...`. Please wait for it to complete.
5. If your Core wallet has not fully synced by this point, you'll need to wait for that to complete before your coins will be visible in your wallet. You can search for your Paper wallet address on the [SHIELD Explorer](https://explorer.shieldx.sh/) to confirm the status of your coins while your wallet syncs.
>>>