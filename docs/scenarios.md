# KeyMaster – How It's Used

*KeyMaster is still in design, so the details below will evolve during development.*

This document has two parts: a short tour of everyday use, then a handful of scenarios showing how different people would fit KeyMaster into their lives.

---

## Part 1: Everyday Use

### Setting Up a Pair

KeyMaster is designed to be used as a pair: a primary you carry and a backup that stays at home. You set up both together.

1. Plug in the primary and choose a PIN or pattern for your first profile. The device generates its keys and initializes the vault.
2. Plug the two KeyMasters into each other with a USB-C cable and choose to pair the backup. Both displays show a short confirmation code; check that they match and confirm on each keypad. No camera, app, or account is involved.
3. Leave the backup plugged in at home, into a computer or straight into your network, so it's always there to sync with (see [Keeping the backup current](#backup-and-recovery)).

The backup isn't an afterthought; it's half of the system, and it's what lets KeyMaster defend itself aggressively (see [Backup and Recovery](#backup-and-recovery)).

To fill the vault, import from your current password manager on a trusted computer, add entries as you go, or save logins through the browser extension as you sign in, confirming each one on the device.

### Unlocking

Enter your PIN on the recessed 12-key capacitive keypad. You can think of it as digits or as a pattern traced across the keys; the device just sees an ordered sequence of touches. The keys are recessed so you can find them by feel, and the keypad is silent, so you can unlock under a table or inside a pocket without anyone seeing or hearing your code.

An optional light haptic tap confirms each registered touch, which makes eyes-free entry more reliable. You can adjust it or turn it off, and there's a silent mode you can switch on before unlocking when you want no feedback at all.

Wrong guesses count. After escalating delays, too many wrong PINs wipe the device (see [Backup and Recovery](#backup-and-recovery)).

### On Any Computer

On a computer you don't control (a library kiosk, a borrowed laptop, a locked-down work machine), KeyMaster offers only a minimal set: smart card, keyboard, and passkey. No storage, no vault. That's also what every computer sees before you unlock.

- **Auto-type.** Pick an entry on the device and have it type the username, the password, or both, as a keyboard. The computer receives keystrokes for that one credential; a keylogger can capture that credential, not your vault.
- **Passkeys (FIDO2).** KeyMaster is a standard passkey authenticator. The site sends a challenge, KeyMaster signs it on the device after you confirm, and only the signature goes back. Nothing reusable crosses, and it won't sign for a look-alike site. Because passkeys are stored as ordinary vault entries, they're backed up to your paired unit, unlike a passkey trapped on one phone or token.
- **Two-factor codes (TOTP).** The device shows or types the current code, so your second factor survives a lost or dead phone. KeyMaster has no battery; a small supercapacitor keeps its clock running through everyday gaps, for weeks at a stretch, and it refreshes the time whenever it's connected. After a very long time unused, it may ask you to confirm the time once.
- **Smart card.** KeyMaster appears as a standard OpenPGP/PIV smart card, so SSH logins, GPG signing, and smart-card logon work with existing tools and no special drivers, including on machines that only allow smart cards. The device asks you to confirm each signature. (A smart-card adapter, for plugging KeyMaster into card readers, is on the roadmap.)

### On Your Own Computers

A computer becomes one of yours when it runs the small KeyMaster helper app and you authorize it from an unlocked profile, choosing what it's allowed: the full vault, credentials only, or just the minimal set. That authorization belongs to the profile, so it only applies once that profile is unlocked.

On an authorized computer, the helper presents your vault as a folder you can browse, edit, and search. The device serves entries on demand as you open them; nothing is written to the computer's disk as a mounted volume, and unplugging closes it. If you'd rather work in a password manager you already know, the vault exports to the KeePass `.kdbx` format used by the KeePass family (KeePassXC on the desktop, KeePassDX, KeePassium, and others on mobile).

### Profiles

Each profile has its own PIN, its own set of entries, and its own keys. One profile is unlocked at a time. You choose which by the PIN you enter, and nothing else (not the computer, not a menu) can pick it for you.

There's no way to prove other profiles exist. Every profile's data is stored as the same kind of anonymous encrypted block, mixed with random filler, and the device never records how many profiles it holds. To anyone examining it, "wrong PIN" and "no such profile" look the same.

Common uses:

- **Travel:** only what you need on the trip. At a border, unlock it, and your banking, crypto, and work credentials don't exist as far as anyone can tell.
- **Duress:** a plausible decoy vault for when someone forces you to unlock.
- **Work and personal:** your employer never sees your personal accounts, and you never auto-type a personal password into a work system.
- **Elevated entries:** for the few catastrophic-if-lost items (wallet seeds, a long-term signing key), a group that asks for a second PIN even after the profile is unlocked.

A few tips: use every profile now and then so its timestamps stay plausible; give decoy profiles realistic content, since an empty vault looks suspicious; keep the duress PIN simple enough to enter under stress; and remember which PIN is which.

### Backup and Recovery

KeyMaster wipes itself rather than let anyone keep guessing. Too many wrong PINs, or a physical break-in, and it destroys its device secret. (The tamper sensors are tuned to ignore ordinary drops and knocks.) There's no backdoor. That's safe only because your data lives in more than one place.

**Keeping the backup current.** A backup has no battery and no radio, so it needs power and a wire. Most people leave it at home, always on: plugged into a computer running the helper, or into the network directly through a USB-C Ethernet adapter, no computer needed. (A single Power-over-Ethernet cable into a safe makes a self-contained backup dock.) Your primary then syncs with it whenever the two can reach each other:

- **At home,** over your home network, or by plugging the two together with a USB-C cable.
- **From anywhere,** if you choose to make your backup reachable over the internet. Whenever your primary is connected, through your own computer or its own network connection, it keeps the backup at home current.

The backup syncs while still locked (it only ever moves encrypted data, and only with your own paired units), so it never needs a PIN entered. A unit that's been offline catches up the moment it's next connected. More units (a second backup at a relative's house, another at the office) work the same way.

**Encrypted export.** You can also save a snapshot of the vault's encrypted contents anywhere: a USB drive, cloud storage. It's opened with key material from a paired KeyMaster or your recovery key, never a typed password alone, so it isn't something an attacker can sit and guess against.

**Recovery shares.** Optionally, split a recovery key into shares (for example, any 3 of 5) held by people or places you trust. Shares recover the keys; the data comes from a surviving encrypted copy, either a paired unit or an export. So if every KeyMaster is gone, enough shares plus an export bring the vault back on a fresh device.

**When a device wipes or is lost,** take out your backup (it's current as of its last sync), buy a replacement, and pair it as your new backup. If you have neither a backup nor shares plus an export, a wiped or lost vault is gone. That's why KeyMaster ships as a pair.

### Sharing

Each profile has its own key pair, like a padlock and its key. To share with someone, you seal an entry with their padlock, and only they can open it.

First, pair with that person once: plug your KeyMasters together (or pair over the network), check that the codes on both displays match, and confirm on both keypads. Their public "padlock" is stored privately in your vault as a contact; nothing about who you share with is published anywhere.

Then pick an entry or a group, add the contact as a recipient, and confirm. The sealed entry reaches them the next time it can; because it's unreadable in transit it can travel through any relay, and you don't need to be online at the same time. Sync is between your own units; sharing is how entries reach other people. A family or a small team shares entries to each person this way, and everyone's private entries stay private.

---

## Part 2: Scenarios

The first few are ordinary users, because that's who KeyMaster is ultimately for. The later ones show where the advanced features matter most.

### 1. The Parent

**Taylor** has three kids. She juggles logins for school portals, after-school activities, pediatricians, insurance, and the family's streaming services, and admits she was reusing a version of "family2019!" for too many of them. Then the family buys its first house, and fifteen accounts become forty: mortgage portal, homeowner's insurance, property tax, utilities, HOA, alarm monitoring.

After a friend's account gets breached, Taylor buys a KeyMaster pair. Her primary lives on her keychain with a pattern she can enter at school pickup without anyone watching. The backup stays plugged into the family desktop, which runs the helper, so whenever her primary is home the two sync on their own. Over a weekend of saving each site as she visits it, her browser's saved-password list goes empty.

She and her spouse pair their KeyMasters once and share a "Household" group: the mortgage, the utilities, the streaming logins. Each of them opens those entries with their own PIN, and neither can see the other's personal accounts. Their teenager gets just the streaming and Wi-Fi entries, shared to her own KeyMaster. When Taylor changes a password after a breach notice, the update reaches the others the next time their devices connect.

When the cable company asks her to confirm account details on a service call, she plugs KeyMaster in under the coffee table and auto-types the account number. No sticky note.

**What it gives her:** no more reuse, nothing saved in a browser the kids also use, household sharing without shared accounts, and a backup that stays current with no chore to remember.

### 2. The Student and Developer

**Jamal** is starting grad school and takes contract development work on the side. His accounts include the university portal, financial aid, the library, GitHub, an SSH key for the lab server, and separate credentials for each of two clients.

He buys a KeyMaster pair, a one-time purchase rather than a subscription. The backup stays plugged into the desktop in his apartment, and he's made it reachable over the internet, so his primary keeps it current from his laptop wherever he is: campus, a café, a client's office. Later he adds a third unit at his parents' house, a second backup that syncs the same way, so a fire or a break-in at the apartment can't take his only copy.

On the lab's shared server, he unlocks under the desk and signs in over SSH through the smart-card interface; the key never leaves the device. For GitHub he uses a passkey that lives in his vault, so it's backed up on his second unit instead of trapped on one phone. The next student at that machine finds nothing of his session.

Each client gets its own profile with its own SSH and GPG keys. At Client A's office, Jamal enters Client A's PIN; Client B's credentials don't exist on that device as far as anyone there can tell. At home, he unlocks his personal profile, which has authorized his own laptop for the full vault, browses credentials as files, rotates a few API tokens, and registers a passkey for a service that just added support.

When his phone is stolen at a concert, his accounts are unaffected, because the phone never held his passwords or passkeys.

**What it gives him:** client credentials kept apart by design, keys that never touch shared machines, and a lost phone that costs a phone, not his digital life.

### 3. The Traveler

**Sarah** works remotely and crosses borders often.

At a co-working space in Bangkok, she plugs KeyMaster into a shared computer. It's not one of hers, so the device offers only the minimal set: smart card, keyboard, and passkey, with no storage. She enters her travel PIN, picks her email entry on the keypad, and auto-types the login. The computer sees keystrokes for one credential and nothing else.

Before each trip, she moves what she'll actually need into her travel profile. At the airport checkpoint she unlocks with her travel PIN: a working password manager with airline, hotel, and email. Nothing on the device records that other profiles exist, and her banking and crypto credentials don't, as far as anyone can tell.

At her rental, she uses her own laptop. Unlocked with her travel PIN, the laptop gets only the minimal set, because the travel profile never authorized it. Unlocked with her primary PIN, the laptop gets her full vault through the helper, and the device syncs with her backup at home over the internet. If KeyMaster is lost or confiscated on the road, she's lost the hardware, not her data.

**What it gives her:** safe logins on computers she can't trust, a border inspection that reveals only what she chose to carry, and a backup at home that's current wherever she is.

### 4. The Corporate Employee

**Marcus** works at a large company with locked-down workstations.

IT has installed the KeyMaster helper on work machines. Marcus enters his work profile's PIN, and because that profile has authorized the work machines for credentials but not the vault, that's exactly what they get. The device appears to Windows as a smart card, so he uses it for what the company already supports: smart-card logon, signing and encrypting email, and the VPN. His personal profile simply isn't unlocked at work.

At home, he unlocks his personal profile on his own laptop to manage personal passwords and the family's shared entries.

The same pattern fits a small business. **Tom** runs a marketing agency with a profile per client, so he never cross-posts or leaks credentials between them. He shares business tools (Slack, project management) by sealing those entries to each employee's KeyMaster, and when a client relationship ends, he exports that client's entries to an encrypted archive and deletes the profile.

**What it gives them:** work and personal kept apart, and standard smart-card infrastructure that just works.

### 5. The Journalist

**Sam** investigates sensitive stories and has to protect sources.

Source communications (encrypted messaging credentials, GPG keys) live in a separate "sources" profile, apart from everyday professional accounts. Reporting where governments surveil and detain, Sam carries a duress PIN that opens only a plausible "cover" profile. The vault stores no count of its profiles, so there's no way to prove the source-protection tools are there.

Interview recordings and the most sensitive documents sit in an elevated group that asks for a second PIN, entered on the device's keypad, even after the profile is unlocked. A single coerced unlock doesn't expose everything.

**What it gives Sam:** isolation between sources and everything else, and deniability that holds up under inspection.

### 6. The Crypto Holder

**Alex** holds several wallets and takes operational security seriously.

His wallet seeds and keys live on KeyMaster, organized by risk: hot-wallet seeds in his daily profile, cold-storage seeds in an elevated group that demands a second PIN. They're backed up to his paired unit like everything else, and for inheritance he's sealed the most important backup phrases to two family members' KeyMasters. At a conference, on a borrowed laptop, the device stays in its minimal mode and the seeds never leave it.

Today, KeyMaster is where his seeds and keys live. Signing transactions on the device itself, with the destination and amount shown on its own display for review before he confirms, is planned as a later firmware addition for specific chains, not a launch feature. When it arrives it will verify what it's handed rather than interpret arbitrary contract code, so Alex will still review unfamiliar contracts in his own tooling.

**What it gives him:** seeds with a hardened, backed-up, deniable home, instead of a steel plate or a sticky note.

### 7. The Grandparent

**Robert**, 72, wants to stay in touch with family online but struggles with passwords.

His KeyMaster shows large, clear labels on its display. His daughter helped him set up entries for his most-used sites: email, news, and video calls with the grandchildren. He plugs in, enters his PIN, and confirms on the keypad when asked.

His daughter shares a "family" group with him. When he needs a new account, she prepares the entry on her own KeyMaster and seals it to his, and it arrives on his device. When he's stuck, she talks him through it on a video call; she's guiding him, not reaching into his device.

His KeyMaster also holds emergency contacts and medical details in a dedicated profile that first responders can open with a clearly marked emergency PIN. His other profiles stay as hidden as anyone else's.

**What it gives him:** strong security he can actually use, and family help without giving up his privacy.

---

## Common Patterns

Across these stories, KeyMaster matches its exposure to the situation: every computer gets the minimal smart-card, keyboard, and passkey set until you unlock, and only computers your profile has authorized get more. Profiles keep the parts of a life apart, with no stored evidence of how many exist. Sharing seals specific entries to specific people. Sensitive actions need a confirmation on the device itself, so a compromised computer can't act on its own. And because the data lives on a backup unit, and optionally in recovery shares and an export, the device can defend itself aggressively without putting the owner's secrets at risk.
