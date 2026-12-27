# Set up your GitHub account and key

_LSE MY481: Generative AI for Social Science Research_

This page sets up everything you need to reach the course's GitHub repositories: a GitHub account, then a key on your computer. Everyone does it: students and the teaching team. If you use more than one computer, do Steps 2 to 7 on each one: a key made on one computer cannot be moved to another. On each computer it adds one new key and one new settings entry. It does not change any key or setting you already have.

## Step 1. Create your course GitHub account

If you have not already done so, create an **anonymised GitHub account** with a username in this exact format: `LSE-XXXXX-2627`. Replace `XXXXX` with your **five-digit candidate number**. Do not use your nine-digit student ID. The final four digits, `2627`, identify the 2026–27 academic year.

Then, in that account:

1. Add your LSE email address.
2. Turn on two-factor authentication (2FA). You cannot join the course organisation without it.
3. Apply for [GitHub Education](https://github.com/education) benefits, which include a free Pro account.

If you are on the teaching team, use the GitHub account that the course organisation knows you by.

The rest of this page calls this "your course GitHub account".

## Step 2. Make the key

**First, choose your route.** In this step and the ones after it, open the section for your route.

- **Mac: Touch ID.** For a Mac with Touch ID, running macOS 26 or later. Your fingerprint unlocks the key.
- **Mac: passphrase.** For any other Mac. A passphrase unlocks the key.
- **Windows: Windows Hello.** For a Windows 11 laptop with Windows Hello set up. Your fingerprint, face or PIN unlocks the key.
- **Windows: passphrase.** For any other Windows laptop. A passphrase unlocks the key.

Run each command in Terminal (macOS) or PowerShell (Windows).

<details>
<summary><strong>Mac: Touch ID</strong></summary>

Run the following in Terminal.

```bash
mkdir -p $HOME/.ssh
sc_auth create-ctk-identity -l my481 -k p-256-ne -t bio
(cd $HOME/.ssh && ssh-keygen -w /usr/lib/ssh-keychain.dylib -K -N "")
```

- If it asks for Touch ID, touch the sensor.
- It then says `Enter PIN for authenticator:`. You have no PIN to enter, so just press Enter. This command was made for USB security keys, which have a PIN. Your Mac uses Touch ID in its place.
- If it asks `Overwrite (y/n)?`, type `y` and press Enter. This is safe. It happens when your Mac's security chip already has another key. The command saves a small pointer file for every key in the chip, and it asks before replacing one that is already there. The replacement is identical, and the key itself is not changed.
- Read the line that starts `Saved ECDSA-SK key to`. If it ends `id_ecdsa_sk_rk_my481`, go on. If it ends only `id_ecdsa_sk_rk`, run these two lines, which give the files the name the later steps use:

```bash
mv $HOME/.ssh/id_ecdsa_sk_rk $HOME/.ssh/id_ecdsa_sk_rk_my481
mv $HOME/.ssh/id_ecdsa_sk_rk.pub $HOME/.ssh/id_ecdsa_sk_rk_my481.pub
```

Your key is now inside your Mac's security chip.

</details>

<details>
<summary><strong>Mac: passphrase</strong></summary>

**First, make a passphrase and save it.** Use the **Passwords** app, which comes with macOS 15 and later.

1. Open the **Passwords** app and click **All** in the sidebar.
2. Click the **New Password** button.
3. For the website or app name, type `MY481 GitHub key`. For the user name, type your course GitHub username.
4. Click the password field and choose **Strong Password**.
5. Click **Save**.

You can use another password manager instead, such as 1Password or Google Password Manager.

**Then make the key.** Run the following in Terminal. Before you run it, be sure to replace `XXXXX` with your LSE candidate number so that the line contains your LSE GitHub username.

```bash
mkdir -p $HOME/.ssh
ssh-keygen -t ed25519 -C "LSE-XXXXX-2627" -f $HOME/.ssh/id_ed25519_my481
```

It asks for a passphrase, twice. Type the one you just saved. Nothing appears on the screen as you type. That is normal.

Whenever your computer asks for the passphrase, look it up and **type it**. Do not copy and paste it: other programs on your computer can read what you copy.

</details>

<details>
<summary><strong>Windows: Windows Hello</strong></summary>

Run the following in PowerShell. Before you run it, be sure to replace `XXXXX` with your LSE candidate number so that the line contains your LSE GitHub username.

```powershell
New-Item -ItemType Directory -Force $HOME/.ssh
ssh-keygen -t ecdsa-sk -C "LSE-XXXXX-2627" -f $HOME/.ssh/id_ecdsa_sk_my481
```

- A Windows Security box opens. Choose this device, and confirm with your fingerprint, face or PIN.
- If the box only offers a USB security key, this route does not work on your laptop. Use **Windows: passphrase**.
- When it asks for a passphrase, press Enter twice. Windows Hello protects this key, so it needs no passphrase.

</details>

<details>
<summary><strong>Windows: passphrase</strong></summary>

**First, make a passphrase and save it** in a password manager, such as 1Password or Google Password Manager.

1. Make up a passphrase of at least four unrelated words, with hyphens between them.
2. Save it as a new item named `MY481 GitHub key`, with your course GitHub username as the user name.

**Then make the key.** Run the following in PowerShell. Before you run it, be sure to replace `XXXXX` with your LSE candidate number so that the line contains your LSE GitHub username.

```powershell
New-Item -ItemType Directory -Force $HOME/.ssh
ssh-keygen -t ed25519 -C "LSE-XXXXX-2627" -f $HOME/.ssh/id_ed25519_my481
```

It asks for a passphrase, twice. Type the one you just saved. Nothing appears on the screen as you type. That is normal.

Whenever your computer asks for the passphrase, look it up and **type it**. Do not copy and paste it: other programs on your computer can read what you copy.

</details>

## Step 3. Tell your computer when to use it

Copy the whole block, paste it into the terminal, and press Enter.

<details>
<summary><strong>Mac: Touch ID</strong></summary>

```bash
cat >> $HOME/.ssh/config << 'EOF'

Host github-my481
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ecdsa_sk_rk_my481
    IdentitiesOnly yes
    SecurityKeyProvider /usr/lib/ssh-keychain.dylib
EOF
```

</details>

<details>
<summary><strong>Mac: passphrase</strong></summary>

```bash
cat >> $HOME/.ssh/config << 'EOF'

Host github-my481
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_my481
    IdentitiesOnly yes
    AddKeysToAgent no
EOF
```

</details>

<details>
<summary><strong>Windows: Windows Hello</strong></summary>

```powershell
Add-Content $HOME/.ssh/config @"

Host github-my481
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ecdsa_sk_my481
    IdentitiesOnly yes
"@
```

Then tell Git to use the copy of SSH that comes with Windows, which is the one that works with Windows Hello:

```powershell
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

</details>

<details>
<summary><strong>Windows: passphrase</strong></summary>

```powershell
Add-Content $HOME/.ssh/config @"

Host github-my481
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_my481
    IdentitiesOnly yes
    AddKeysToAgent no
"@
```

</details>

This adds one entry, named `github-my481`, to your SSH settings. It applies only to this course.

## Step 4. Give GitHub the public half of the key

Print it:

<details>
<summary><strong>Mac: Touch ID</strong></summary>

```bash
cat $HOME/.ssh/id_ecdsa_sk_rk_my481.pub
```

You get one long line that starts `sk-ecdsa-sha2-nistp256`. Copy that line.

</details>

<details>
<summary><strong>Mac: passphrase</strong></summary>

```bash
cat $HOME/.ssh/id_ed25519_my481.pub
```

You get one line that starts `ssh-ed25519` and ends with your username. Copy that line.

</details>

<details>
<summary><strong>Windows: Windows Hello</strong></summary>

```powershell
cat $HOME/.ssh/id_ecdsa_sk_my481.pub
```

You get one long line that starts `sk-ecdsa-sha2-nistp256` and ends with your username. Copy that line.

</details>

<details>
<summary><strong>Windows: passphrase</strong></summary>

```powershell
cat $HOME/.ssh/id_ed25519_my481.pub
```

You get one line that starts `ssh-ed25519` and ends with your username. Copy that line.

</details>

Go to <https://github.com/settings/ssh/new>, logged in as your course GitHub account. Then:

1. For "Title", type `my481-wt27` followed by a name for this computer, for example `my481-wt27-laptop`. Each computer's key needs its own title, so that you can tell them apart.
2. Leave "Key type" as **Authentication Key**.
3. Paste the line into the "Key" box.
4. Click "Add SSH key".

## Step 5. Tell your computer how to recognise GitHub

This saves GitHub's own public key on your computer, so that it knows it is talking to the real GitHub. GitHub publishes the key [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints).

<details>
<summary><strong>Mac: Touch ID</strong></summary>

```bash
echo "github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl" >> $HOME/.ssh/known_hosts
```

</details>

<details>
<summary><strong>Mac: passphrase</strong></summary>

```bash
echo "github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl" >> $HOME/.ssh/known_hosts
```

</details>

<details>
<summary><strong>Windows: Windows Hello</strong></summary>

```powershell
Add-Content $HOME/.ssh/known_hosts "github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl"
```

</details>

<details>
<summary><strong>Windows: passphrase</strong></summary>

```powershell
Add-Content $HOME/.ssh/known_hosts "github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl"
```

</details>

## Step 6. Test the connection

```bash
ssh -T github-my481
```

It asks you to unlock your key. Touch the sensor when you see `Confirm user presence`, confirm in the Windows Security box, or type your passphrase.

It worked if you see your own username in a line like this:

```
Hi LSE-XXXXX-2627! You've successfully authenticated, but GitHub does not provide shell access.
```

> [!WARNING]
> **If you see something else**
>
> - **`Permission denied (publickey)`**: GitHub does not have your key. Repeat Step 4, and check you were logged in as your course GitHub account. Then run this step again.
> - **`Hi` followed by a different username**: you added the key to a different GitHub account. Go to [Start again](#start-again) at the end of this page.
> - **`Could not resolve hostname github-my481`**: the entry from Step 3 is missing. Repeat Step 3, then run this step again.
> - **`Are you sure you want to continue connecting?`**: type `no`. Your computer does not recognise GitHub. Repeat Step 5, then run this step again.
> - **`REMOTE HOST IDENTIFICATION HAS CHANGED`**: stop, and tell the teaching team.
> - **`Connection timed out` or `Connection refused`**: your network blocks this kind of connection. Try another network, or ask the teaching team.
> - **On Windows, any other error**: close PowerShell, open it again with **Run as administrator**, and run this step again.
> - **Anything else**: go to [Start again](#start-again) at the end of this page.

## Step 7. Tell Git to use the key for course repositories

```bash
git config --global url."git@github-my481:lse-my481/".insteadOf "https://github.com/lse-my481/"
```

Check it:

```bash
git ls-remote https://github.com/lse-my481/wt27-announcements
```

Unlock your key again. It worked if you see one or more lines ending in `refs/...`.

> [!WARNING]
> **If you see something else**
>
> - **`Repository not found`**: your key works, but you have not yet joined the course organisation. Accept the invitation described in [Getting started with MY481](https://github.com/lse-my481/wt27-getting-started), then run the check again.
> - **It asks for a username or password, or opens a sign-in window**: the setting at the top of this step was not saved. Press Ctrl-C or close the window, run the first command in this step again, then run the check again.
> - **Anything else**: go to [Start again](#start-again) at the end of this page.

You are done. From now on, your computer asks you to unlock the key each time you clone, pull or push a course repository.

## Start again

If you get stuck, remove everything this page made and begin again at Step 2. These steps remove only what this page made. They do not touch your GitHub account, or any other key, password or setting. One thing stays behind: the lines from Step 5 that let your computer recognise GitHub. They are harmless.

**1. Delete the key from GitHub.** Go to <https://github.com/settings/keys>, logged in as your course GitHub account, and delete the key with this computer's title from Step 4 (for example `my481-wt27-laptop`).

**2. Remove the Git setting.**

```bash
git config --global --remove-section url."git@github-my481:lse-my481/"
```

If it says `no such section`, there was nothing to remove.

**3. Remove the settings entry.** Open your SSH settings file in a text editor:

<details>
<summary><strong>Mac: Touch ID</strong></summary>

```bash
open -e $HOME/.ssh/config
```

</details>

<details>
<summary><strong>Mac: passphrase</strong></summary>

```bash
open -e $HOME/.ssh/config
```

</details>

<details>
<summary><strong>Windows: Windows Hello</strong></summary>

```powershell
notepad $HOME/.ssh/config
```

</details>

<details>
<summary><strong>Windows: passphrase</strong></summary>

```powershell
notepad $HOME/.ssh/config
```

</details>

Delete the line `Host github-my481` and the indented lines under it. Leave everything else. Save the file and close it.

**4. Delete the key from your computer.**

<details>
<summary><strong>Mac: Touch ID</strong></summary>

List the keys in your Mac's security chip:

```bash
sc_auth list-ctk-identities
```

Find the row labelled `my481` and copy its public key hash. Put the hash in place of `HASH` below, then run both lines.

```bash
sc_auth delete-ctk-identity -h HASH
rm $HOME/.ssh/id_ecdsa_sk_rk_my481 $HOME/.ssh/id_ecdsa_sk_rk_my481.pub
```

</details>

<details>
<summary><strong>Mac: passphrase</strong></summary>

```bash
rm $HOME/.ssh/id_ed25519_my481 $HOME/.ssh/id_ed25519_my481.pub
```

Then delete the item `MY481 GitHub key` from your password manager.

</details>

<details>
<summary><strong>Windows: Windows Hello</strong></summary>

```powershell
Remove-Item $HOME/.ssh/id_ecdsa_sk_my481, $HOME/.ssh/id_ecdsa_sk_my481.pub
git config --global --unset core.sshCommand
```

</details>

<details>
<summary><strong>Windows: passphrase</strong></summary>

```powershell
Remove-Item $HOME/.ssh/id_ed25519_my481, $HOME/.ssh/id_ed25519_my481.pub
```

Then delete the item `MY481 GitHub key` from your password manager.

</details>

**5. Begin again at Step 2.**
