# safepal vs trezor: Which Hardware Wallet Should You Buy, and Which Model Is Actually Worth the Money?

**Buy a SafePal S1 if your priority is inexpensive air-gapped signing, broad multi-chain support, and a simple phone-based workflow. Buy a Trezor if you want fully open, reproducible firmware, stronger smart-contract verification, Shamir backup options, and a more mature desktop ecosystem.**

The cheapest like-for-like comparison is not SafePal S1 versus Trezor Safe 7. The S1 costs **$49.99**, while the Safe 7 costs **$249**. Trezor’s **$59 Safe 3** is the fair budget rival. For a touchscreen, compare SafePal’s **$89.99 S1 Pro** with Trezor’s **$129 Safe 5**; neither SafePal model has a touchscreen, but the S1 Pro gives you a sturdier air-gapped device for $40 less than the Safe 5.

If you already know you want the S1, you can [👉 check the current SafePal S1 price and package on the official store](https://www.safepal.com/store/s1?ref=mjg0mjj). I earn a commission if you buy through that link, at no extra cost to you. That incentive is why I am being explicit about the S1’s weak points below: a commission only helps me if you keep the wallet and are glad you bought it.

## SafePal’s current hardware lineup, prices and differences

SafePal currently lists three hardware wallets. Prices below are the official US dollar list prices before tax, duty and shipping.

| Model and official price | Signing and connectivity | Screen and key differences | Best fit | Buy |
| --- | --- | --- | --- | --- |
| **SafePal S1 — $49.99** | 100% air-gapped QR signing; no Bluetooth, Wi-Fi or NFC. USB-C is for charging and firmware updates. | 1.3-inch colour screen, physical buttons, 400 mAh battery, CC EAL 6+ secure element, passphrase support. | Cheapest true air-gapped option; best value in the range. | [ Buy the SafePal S1 from the official store](https://www.safepal.com/store/s1?ref=mjg0mjj) |
| **SafePal S1 Pro — $89.99** | QR signing like the S1; air-gapped. | Upgraded air-gapped model with an aluminium-and-glass body and a larger battery than the S1. Still uses a small 1.3-inch screen with buttons rather than a touchscreen. | Buyers who like the S1’s design but want a more durable-feeling body. | [ Check SafePal’s official hardware store for the S1 Pro](https://www.safepal.com/store/s1?ref=mjg0mjj) |
| **SafePal X1 — $69.99** | Bluetooth and USB-C; every transaction is sent over Bluetooth, so it is **not** air-gapped. | Bluetooth-oriented model with a 1.8-inch mono LCD. Same SafePal app and coin support approach as the other models. | Buyers who specifically want Bluetooth convenience and accept a wireless connection. | [ See current SafePal models on the official store](https://www.safepal.com/store/s1?ref=mjg0mjj) |

All three pair with the SafePal app on iOS and Android and support the same broad range of coins. SafePal also sells an optional Cypher metal seed backup separately. Hardware carries a **one-year warranty**, starting from activation for hardware wallets.

There is no subscription or renewal fee for owning any of these devices. The costs to watch are optional app services: SafePal charges **0.2% on swap and bridge orders** in its app, on top of network and provider fees. Buying or selling crypto through third-party providers carries those providers’ own fees. None of that is necessary for basic offline storage.

## Trezor’s current range, for a fair price comparison

Trezor’s current Safe series starts lower than many buyers assume and climbs steeply at the flagship end.

| Trezor model | Official price | Screen and connection | What the extra money buys |
| --- | ---: | --- | --- |
| **Safe 3** | **$59** | 0.96-inch monochrome screen, buttons, USB-C | EAL6+ secure element, open firmware and Trezor Suite in a simple entry-level device |
| **Safe 5** | **$129** | 1.54-inch colour touchscreen, USB-C | Gorilla Glass 3 touchscreen with haptics, shuffled PIN keypad, SLIP-39 and multi-share backup options |
| **Safe 7** | **$249** | 2.5-inch colour touchscreen at 520 × 380, haptics, USB-C, Bluetooth and Qi2 charging | The largest screen, wireless convenience, Bluetooth support with a full iOS-compatible Safe 7 workflow, and a three-chip design using TROPIC01, an EAL6+ Optiga element and an STM32U5 |

The Safe 7 is the smoothest device in either range, but it is five times the price of an S1. Do not pay that premium unless you will actually use its screen, Bluetooth and broader device experience. For most people deciding between these brands, the real contest is **S1 against Safe 3**, with Safe 5 as the step-up alternative.

## The security difference is about threat models, not an EAL sticker

Both brands’ relevant models use certified secure elements. The S1 has a CC EAL 6+ secure element, PIN and passphrase support, anti-tamper protections and a self-destruct mechanism. Current Trezor models also have EAL6+ secure elements. Chip-level certification alone therefore does not settle this comparison.

The meaningful difference is how each wallet reduces risk.

### SafePal removes connections; Trezor exposes the code

With an S1 or S1 Pro, transaction data moves by QR code. The phone displays a transaction, the wallet scans it with its camera, signs offline and displays a signed QR code for the phone to broadcast. There is no Bluetooth, Wi-Fi or NFC radio to attack, and USB is not used for normal transaction signing.

That physical isolation is a genuine advantage. It removes entire categories of remote and cable-based attack. It also makes these wallets less convenient: you need a phone camera, you handle more QR scanning, and firmware updates require a different procedure.

For an S1 update, you download **`upgrade.bin`** from SafePal’s official upgrade page on a PC, enter update mode, connect by USB and copy the file to the device’s virtual disk. The filename must be exactly `upgrade.bin`. SafePal advises backing up the recovery phrase first. USB is therefore not completely absent from the product’s life cycle; it is just absent from routine signing.

Trezor takes the opposite approach. Its firmware is open source, with reproducible builds for its current models. Other people can inspect the code, compile it and compare the result with the published binaries. Trezor’s devices normally connect by USB-C, while the Safe 7 also offers Bluetooth.

SafePal’s “open source” description needs a much more careful reading. It publishes essential interface-layer code for the S1 and X1, including screens and wallet flows, under GPL-3.0. But the code that generates keys, signs transactions and handles core cryptography is not published. The bootloader, secure-chip code and a complete build system are also not provided, and there is no equivalent public S1 Pro repository. The published code has also been reported as running behind released firmware.

You cannot independently rebuild SafePal’s shipped firmware and compare it with the official binary. SafePal has said its devices refuse unofficial firmware and that it is evaluating verifiable builds. That is not the same position Trezor is in today.

**Practical conclusion:** if independent code inspection is your top requirement, Trezor wins outright. If your threat model prioritises eliminating wireless and USB signing paths at minimum cost, SafePal’s approach has a real, concrete appeal.

## Smart-contract signing is SafePal’s least-discussed weakness

People often compare hardware wallets by chip certification and coin count, then approve a malicious token permission without being shown the important details.

On SafePal’s published S1 and X1 firmware, the device and app display a matching verification code. That helps demonstrate that signing data was not altered in transit. It does **not** prove that the transaction does what you think it does.

For a token approval, SafePal’s screen shows the token but not the approval amount or the spender. Other contract data can appear as raw hexadecimal. SafePal says the S1 Pro signs the same way, although that part rests on the company’s statement rather than a published S1 Pro code repository.

Trezor’s firmware, since version **2.12.4**, decodes contracts in Trezor’s registry. For contracts outside that registry, it shows a blind-signing warning. There is no setting that quietly switches that warning off. You can still choose to continue, and a transaction Trezor cannot decode still requires trust—but you get a clearer warning and, for recognised contracts, more meaningful information.

If you regularly use new DeFi protocols, sign unusual permissions or interact with contracts through multiple wallets, this is a strong reason to choose Trezor. SafePal’s low price does not compensate for being casual about approvals. If you buy an S1 primarily for long-term storage, the safer habit is to keep long-term funds away from routine dApp activity and use a separate wallet for experimentation.

## Backup, recovery and losing the device

Neither device contains your coins. Your assets remain on their blockchains; the wallet protects the keys. If the hardware is lost or breaks, recovery depends on your backup.

SafePal uses a standard **BIP39 recovery phrase**, supports passphrases and can be restored on another SafePal device or a compatible BIP39 wallet. Its manuals describe 12-, 18- and 24-word phrases. The S1 also allows passphrases up to 60 characters.

Trezor supports BIP39 as well as **SLIP-39/Shamir-style split backups**, depending on model and setup. Multi-share backup lets you divide recovery material into physical shares rather than relying on one complete phrase stored in one place. This is valuable for larger holdings or inheritance planning, although it also adds procedures you must understand and test.

One migration trap is easy to miss: the **Trezor Safe 5 creates a 20-word SLIP-39 backup by default**, which a SafePal S1 cannot restore. If you might move that recovery backup between the two brands, choose a shared BIP39 backup during Trezor setup instead. Do not assume that because both devices display recovery words, every word format is interchangeable.

A passphrase adds protection, but forgetting it is equivalent to losing part of the backup. Write down exactly how your backup is constructed and keep it offline. Never enter a recovery phrase into a website, support form, app pop-up or “verification” page.

## Coins, chains, staking and everyday compatibility

SafePal advertises **200+ blockchains**, unlimited coins and tokens through its asset model, NFT support, swaps, staking and dApp access through the SafePal app. That 200+ figure is a count of blockchain networks, not a directly comparable token count.

Trezor describes support for thousands of coins and tokens through Trezor Suite and more than 30 third-party wallets. It also cites access to over 70,000 dApps through compatible connections. Trezor works with **MetaMask and Rabby**, which matters if you prefer those interfaces instead of adopting a manufacturer’s app as your main hub.

SafePal’s app is more central to the experience. It is clean and convenient for mobile-first users, with iOS and Android support, a browser extension and in-app swaps. SafePal’s weaker area is desktop and third-party-wallet flexibility. Its chain list also includes networks such as Hedera, Sui, TON, NEAR, Cosmos, Kaspa, Aptos and Filecoin that a Trezor model may not list directly, while Trezor lists assets such as Cardano and Monero that are not on SafePal’s corresponding list. Check your exact assets and tokens—not just the blockchain name—before choosing.

There are also meaningful staking details:

- **SafePal** documents TON staking through Tonstakers on its hardware models, TRX staking through XYSwap on supported models, and BNB and ETH Earn in its materials. dApps are generally handled through the SafePal app.
- **Trezor Suite** supports staking Ethereum, Solana, Cardano and Tron. Ethereum staking goes through Everstake. While staked, that ETH sits in Everstake’s pool, which Trezor says the device no longer protects until it is unstaked and claimed.
- Trezor’s **Bitcoin-only firmware has no Ethereum support**. If you want ETH staking or EVM DeFi, you need the standard firmware.

SafePal does **not** offer a Bitcoin-only hardware edition. If you hold only Bitcoin and want a firmware environment stripped of altcoin and smart-contract functionality, Trezor is the better match.

Screen size also affects safety, not just comfort. The S1’s 1.3-inch screen is usable for checking addresses and amounts, but cramped compared with the Safe 5 or Safe 7. Trezor’s larger touchscreen makes long addresses and contract details easier to inspect. On the other hand, Trezor’s Safe 3 has a smaller 0.96-inch monochrome screen than the S1, so the S1 is not automatically the worst screen at the budget end.

## Track record: include the 2021 flaws and the 2026 data breaches

A useful comparison should not treat security history as a scoreboard of who has the scariest headline.

In **February 2021**, Kraken Security Labs reported a firmware downgrade issue and tamper-detection weaknesses on the SafePal S1. The attack required physical access and specialised handling of the device. SafePal addressed the downgrade issue in firmware **V1.0.24**, released on February 16, 2021. This should not be presented as evidence that S1 funds are currently being stolen. It is also reasonable to note that independent device research from 2021 remains the prominent public review, rather than treating the age of the report as a reason to ignore transparency concerns.

More recently, SafePal disclosed on **August 16, 2026** that a flaw in an order-tracking plugin exposed customer order information for approximately **39,798 customers**. Reported exposed fields included name, email, address, phone number and purchase details. SafePal said recovery seeds, private keys and payment data were not exposed.

Reporting on the incident described phishing emails and calls following the exposure, including fake claims about an X1 firmware update. SafePal said it removed more than 30 phishing sites, reduced data retention to 90 days and hired an external security firm. The uncomfortable part is the timeline: reporting indicates SafePal received a report in early May, initially treated it as isolated and found the broader flaw after a full review began in July.

Trezor’s 2026 record is not clean either. A fulfilment partner was breached in August 2026; Trezor said wallets and devices were not compromised. It also reported an incident involving email provider **Brevo**, with phishing associated with Trezor’s address reported on September 9. Customer-data breaches and device compromises are different events, but leaked order and contact details make targeted phishing much more convincing.

For either brand, the practical rule is the same:

- Buy directly from the manufacturer or a confirmed authorised reseller, never from a listing offering a pre-initialised device.
- Complete the device authenticity check at first startup where offered.
- Treat unexpected firmware-update messages, seed-verification pages and “wallet validation” links as hostile until independently verified.
- Remember that neither SafePal nor Trezor support will ever need your seed phrase.

## Which one should you buy in your situation?

### Choose SafePal S1 when price and air-gapping decide it

The S1 is the easiest recommendation at **$49.99**. Its closest Trezor rival, the Safe 3, is only $9.01 more, so “S1 is dramatically cheaper” is not the argument. The real argument is **S1’s QR-only isolation and multi-chain app experience versus Safe 3’s open firmware and Trezor ecosystem for almost the same money**.

The S1 makes sense if you hold assets across several networks, prefer managing them on a phone, want QR signing without Bluetooth or Wi-Fi, and mostly care about secure storage rather than frequent contract interactions.

It is a weaker choice if you need readable contract approvals, Shamir backup, a large touchscreen, extensive third-party wallet compatibility or code you can independently build.

For that combination of price, air-gapped signing and broad mobile asset support, [👉 order the SafePal S1 directly from SafePal](https://www.safepal.com/store/s1?ref=mjg0mjj). Ordering from the official store also avoids the risks that come with marketplace devices of uncertain provenance.

### Choose S1 Pro only if you specifically want the better body

At **$89.99**, the S1 Pro costs $40 more than the S1. It signs the same way and does not add a touchscreen. Its aluminium-and-glass construction and larger battery can justify the difference if you carry the device regularly or simply dislike the cheaper feel of budget hardware.

For pure security per dollar, the S1 remains the better buy. If your budget can stretch to $129 and you want open firmware plus a proper touchscreen, comparing the S1 Pro with Trezor Safe 5 is more useful than assuming the S1 Pro is Trezor’s automatic upgrade.

### Be cautious with the X1 at $69.99

The X1 costs $20 more than the S1 but gives up full air-gapping because it signs over Bluetooth. Buy it because you prefer Bluetooth—not because you assume a higher model number means stronger physical isolation.

If wireless convenience is your main goal, Trezor’s broader wallet compatibility and open firmware become harder to overlook. If physical isolation is the reason you were considering SafePal in the first place, spend less on the S1 or step up to the S1 Pro instead.

### Choose Trezor Safe 3, Safe 5 or Safe 7 by budget and screen

**Safe 3 at $59** is the rational Trezor choice for cost-conscious buyers. You give up SafePal’s air gap and get open, reproducible firmware, an EAL6+ secure element, a strong desktop ecosystem and Shamir-related Trezor options for only $9.01 more than an S1. Its small monochrome screen and button-only interface are the main compromises.

**Safe 5 at $129** is the value step-up for people who verify a lot on-device. Its colour touchscreen, haptics, Gorilla Glass 3 and clearer backup choices make it easier to live with than a tiny button-operated screen. The main caution is backup compatibility: choose BIP39 during setup if you may later restore into a SafePal.

**Safe 7 at $249** is for buyers who genuinely want the best hardware experience rather than the best value. The 2.5-inch touchscreen, Bluetooth, USB-C, Qi2 charging and iOS-compatible workflow are premium features. The S1’s security advantages do not disappear because the Safe 7 costs more, and the Safe 7’s price does not make SafePal’s closed signing code acceptable to an open-source purist. They are simply built around different priorities.

## The short version

For **low-cost air-gapped storage with broad mobile multi-chain support**, SafePal S1 is a sensible buy and remains my pick from SafePal’s range. For **auditable code, clearer contract warnings, flexible backups and stronger third-party integration**, Trezor is the stronger choice, usually starting with the $59 Safe 3 rather than the $249 Safe 7.

Whichever you choose, spend less time comparing advertised coin counts and more time checking three things: whether your exact assets are supported, how the device shows approvals you care about, and whether its recovery backup can be restored elsewhere. Those three checks prevent more expensive mistakes than saving $9.01 on the device ever will.
