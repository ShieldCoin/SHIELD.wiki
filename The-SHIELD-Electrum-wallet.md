![](https://i.imgur.com/nUt8lqh.png)
<p>In this article, we go more in-depth about the Electrum wallet of SHIELD.

Here we detail how you can send and receive SHIELD using the Electrum wallet, how you can switch to and from using the Electrum wallet, about backing up your wallet, and more.</p>
1. [Send from Electrum](#send-from-electrum)
2. [Receive with Electrum](#receive-with-electrum)
3. [Wallet Backup](#wallet-backup)
4. [Changing Wallet Type](#changing-wallet-type)

<h2>Send from Electrum</h2>

![](https://i.imgur.com/rtAom0Q.png)

To send SHIELD with the Electrum wallet, please start by choosing the `Send` tab.

>>>
1. Fill in the `Pay to` field with your desired destination address.
2. (optional) You can fill in a description for the transaction here, which is stored **locally** (not sent to the network) and can be used to help you keep track of where and what a transaction was for.
3. Fill in the `Amount` field with the number of SHIELD you want to send.
4. Press `Send` to send your coins across the network!
>>>

<h2>Receive with Electrum</h2>

![](https://i.imgur.com/dkzDeTL.png)

To begin receiving SHIELD with the Electrum wallet, please start by choosing the `Receive` tab.

>>>
1. Your newest address is shown in the field `Receiving address`. You can give this SHIELD address to people directly, and you can start receiving SHIELD with it right away.
>>>

The other fields are completely optional, but you can fill them in and continue to make a full (and optionally signed) payment request. However, this method is not yet in common use and is not fully compatible with all wallets, so is not recommended.

<h2>Wallet Backup</h2>

![](https://i.imgur.com/unbUK2z.png)

**Keeping a backup of your wallet is very important!**

There are two main ways to back up your wallet.

Both ways will allow you access to all of your coins, but Method B allows you to save some extra optional data, and allows encryption for safer backup storage.

(We recommend using Method A, or both!)

**Method A) Seed backup**

>>>
Your recovery "seed words" are used as a base, which the wallet uses to generate all past and future keys. This allows you full access all the coins held by that wallet (regardless of address) by simply re-entering these words.

1. In the Menu bar, choose `Wallet > Seed`.
2. Write down the shown seed words in a safe place, in the exact order they appear.

To restore your seed later, simply choose `I already have a seed` during the Electrum wallet setup wizard (`File > New/Restore`).
>>>

**Method B) Wallet file backup**

>>>
This method saves not only all your coins, but **also your transaction descriptions and other custom data**. You may also encrypt this file with a password (`Wallet > Password`), for safer storage.

1. In the Menu bar, choose `File > Save copy`.
2. Choose a location to save your wallet file.

Keep in mind that if your wallet is encrypted with a password, this file will also require that password to open it.
To restore this wallet at a later time, choose `File > Open` in the Menu bar, and choose the wallet file that you saved.
>>>

<h2>Changing Wallet Type</h2>

<h3>Switch to/from the Webwallet</h3>

Electrum -> `Webwallet`:

>>>
1. Sign up for a Webwallet account [here](https://wallet.shieldx.sh/signup).
2. Log into your new account [here](https://wallet.shieldx.sh/login).
3. Create a Webwallet receiving address in the [Send/Receive tab](https://wallet.shieldx.sh/wallet).
4. Send your SHIELD from the Electrum to your new Webwallet address [with the Send tab](#send-from-electrum).
>>>

`Webwallet` -> Electrum:

>>>
1. Download the Electrum wallet [here](https://github.com/ShieldCoin/SHIELD/releases/tag/electrum).
2. Create a new seed.
3. Send your SHIELD from the Webwallet [to your new Electrum wallet](#receive-with-electrum).
>>>

<h3>Switch to/from Core wallet</h3>

Electrum -> `Core`:

>>>
1. Download the Core wallet [here](https://github.com/ShieldCoin/SHIELD/releases/tag/stable).
2. Run the Core wallet, and [generate a receive address](The-SHIELD-Core-Wallet#receive-shield). You don't need to wait for sync to complete before doing this.
3. [Send](electrumwallet.md#send-from-electrum) your SHIELD from the Electrum wallet to your Core wallet receive address.
4. If your Core wallet has not synced yet, you'll need to wait before your coins will be visible in your wallet. You can search for your transaction ID or Core wallet address on the [SHIELD Explorer](https://explorer.shieldx.sh/) to check the status of your transaction.
>>>

`Core` -> Electrum:

>>>
1. Download the Electrum wallet [here](https://github.com/ShieldCoin/SHIELD/releases/tag/electrum).
2. Create a new seed in the Electrum wallet.
3. [Send](The-SHIELD-Core-Wallet#send-shield) your SHIELD from the Core wallet [to your new Electrum wallet](receive-with-electrum).
>>>

<h3>Switch to/from Paper wallet</h3>

Electrum -> `Paper wallet`:

>>>
1. Create a Paper wallet [here](https://paper.shieldx.sh/).
2. Send your SHIELD to the Paper wallet address [with the Send tab](#send-from-electrum).
>>>

`Paper wallet` -> Electrum:

>>>
1. Download the Electrum wallet [here](https://github.com/ShieldCoin/SHIELD/releases/tag/electrum).
2. Create a new seed.
3. In the Menu bar, choose `Wallet > Private keys > Sweep`.
4. Enter your Paper wallet private key in the box in the format: `p2pkh:KEY`, where `p2pkh:` should be typed as-is, and `KEY` is the private key.
5. Hit Sweep.
6. If your Paper wallet held coins, you will now see a premade transaction in the Send tab. Press Send to finish sending your coins from your Paper wallet to the Electrum. **WARNING: This will make your Paper wallet unusable.**
>>>