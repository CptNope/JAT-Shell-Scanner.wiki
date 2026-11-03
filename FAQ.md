<details><summary><b>Can a WordPress plugin really detect a bug in PHP?</b></summary>

It can tell whether your PHP version is vulnerable, which temporary protections are on, and whether the traces researchers describe appear in your logs — and it can find the backdoors an attacker leaves afterwards. It **can't** see inside PHP's memory or stop the attack; only updating PHP does that.
</details>

<details><summary><b>Will it change, quarantine or delete anything?</b></summary>

Scans never do. Changes happen only when you click a fix button (or run `wp jat-shell fix`): a file is moved into quarantine and renamed so it can't run, or an admin is made a Subscriber. Every fix can be undone from the **Quarantine** tab. See [One-click fixes](https://github.com/CptNope/JAT-Shell-Scanner/blob/main/If-Your-Site-Is-Compromised#one-click-fixes).
</details>

<details><summary><b>Will it slow my site down?</b></summary>

No. It does nothing for visitors. Scans run only when you click **Scan** or on the weekly schedule, in short slices.
</details>

<details><summary><b>It says "Vulnerable". Was I hacked?</b></summary>

Not necessarily. "Vulnerable" means no evidence of a break-in was found, but your PHP or WordPress can be attacked. Get it updated, then scan again.
</details>

<details><summary><b>It says "No signs". Am I definitely safe?</b></summary>

It means none of the known traces were found. Attackers can rename and rewrite things, and PHP2Shell's memory leak leaves nothing on disk, so no scanner can promise 100%. If your site ran a vulnerable PHP after October 17, 2026, change your passwords and keys anyway.
</details>

<details><summary><b>Does it work alongside Wordfence / Sucuri / Solid Security / my host's scanner?</b></summary>

Yes. It's narrowly focused on these two attacks and recognises those tools' files. It complements them rather than replacing them.
</details>

<details><summary><b>Does it send my data anywhere?</b></summary>

No. See [Privacy and stored data](https://github.com/CptNope/JAT-Shell-Scanner/blob/main/How-It-Works#privacy-and-stored-data).
</details>

<details><summary><b>Can I remove it once I'm sure my site is clean?</b></summary>

Yes — deactivate and delete it; it removes everything it stored. Keeping it gives you weekly checks and alerts as new indicators are added.
</details>

<details><summary><b>I installed a version before 1.6 from GitHub. How do I move to 1.6?</b></summary>

Version 1.6 renamed the plugin to JAT Shell Scanner, including its folder (`jat-shell-scanner`) and this repository, so older copies don't update to it by themselves. Deactivate the old copy, upload `jat-shell-scanner.zip` from the [latest release](https://github.com/CptNope/JAT-Shell-Scanner/releases/latest) and activate it, then remove the old `wp2shell-scanner` folder with your host's file manager or SFTP. Removing it that way keeps your settings, scan history and quarantine; **Delete** on the Plugins screen would erase them.
</details>
