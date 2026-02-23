<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Week 6 — Password Cracking (JtR &amp; Hashcat)</h1>
<hr>
<h2>Deliverable 8 — Password Cracking Content</h2>
<h3>Grabbing Password Hashes from <code>/etc/shadow</code></h3>
<p>The <code>/etc/shadow</code> file stores hashed passwords for Linux system accounts. Only root (or privileged users) can read it.</p>
<pre><code class="language-bash">sudo cat /etc/shadow
</code></pre>
<p>To grab <strong>only lines that actually contain a hash</strong> — filtering out locked accounts (<code>*</code>, <code>!</code>, or empty fields that have no crackable hash):</p>
<pre><code class="language-bash">sudo grep -E '^\w+:\$[0-9a-z]+\$' /etc/shadow
</code></pre>
<p>The regex matches lines where the second field starts with <code>$</code> (the hash marker). Accounts locked with <code>*</code> or <code>!</code> have no valid hash and will never crack.</p>
<hr>
<h3>Format of <code>/etc/shadow</code></h3>
<p>Each line has 9 colon-delimited fields:</p>
<pre><code>username:$algorithm$salt$hash:lastchange:min:max:warn:inactive:expire:reserved
</code></pre>
<p>The password field (<code>$algorithm$salt$hash</code>) breaks down as:</p>

Component | Example | Meaning
-- | -- | --
Algorithm ID | $6$ | SHA-512
Salt | rounds=5000$xyz | Random value preventing rainbow table attacks
Hash | [long base64 str] | SHA-512(salt + password)


<p><strong>Useful runtime commands:</strong></p>
<ul>
<li>Press <code>s</code> for status while cracking</li>
<li>Press <code>q</code> to quit</li>
<li>Cracked hashes appear in <code>cracked.txt</code> in the format <code>hash:plaintext</code></li>
</ul>
<hr>
<h2>Deliverable 9 — Password Reflections</h2>
<p>This lab made the fragility of passwords concrete in a way that theory doesn't. When you have the shadow file, cracking isn't a question of <em>if</em> — it's a question of how long your wordlist takes.</p>
<p><strong>Challenges encountered:</strong> Getting the JtR wordlist sizing right was the trickiest part. Running a broad wordlist against SHA-512 hashes on a Kali VM with no GPU is painfully slow. The fix — trimming down to targeted mangled lists from the Week 5 cewl/rsmangler workflow — translates directly here. Specificity beats scale every time.</p>
<p><strong>What wasn't immediately obvious:</strong> The relationship between the <code>$6$</code> prefix in the shadow file and the <code>-m 1800</code> flag in hashcat isn't intuitive. The algorithm identifier in the shadow file and the hashcat mode number are completely separate naming schemes for the same algorithm. It's easy to run hashcat against the wrong mode and get zero results with no real error message. The <a href="https://passlib.readthedocs.io/en/stable/modular_crypt_format.html">Passlib reference</a> is the cleanest resource for mapping between them.</p>
<p><strong>On password generators and managers:</strong> This lab makes a compelling case for both. Every hash cracked in this exercise came from a password rooted in personal information — character names, places, hobbies scraped straight from a biography page. A password manager generates strings like <code>T#9kLmvX2@wq</code> that don't appear in any wordlist and can't be constructed from a cewl crawl of your online presence. The Week 5 attack only worked because users chose memorable, personal passwords. A randomly generated 16-character password would have survived the same wordlist approach entirely intact, and even a direct SHA-512 crack against rockyou wouldn't touch it.</p>
<p>The broader lesson: password reuse combined with personal information is catastrophic. One compromised system with weak shadow hashes cascades into every account sharing the same password — exactly what the loot table from Deliverable 7 maps out for future exploitation.</p></body></html><!--EndFragment-->
</body>
</html># Week 6 — Password Cracking (JtR & Hashcat)

---

## Deliverable 8 — Password Cracking Content

### Grabbing Password Hashes from `/etc/shadow`

The `/etc/shadow` file stores hashed passwords for Linux system accounts. Only root (or privileged users) can read it.

```bash
sudo cat /etc/shadow
```

To grab **only lines that actually contain a hash** — filtering out locked accounts (`*`, `!`, or empty fields that have no crackable hash):

```bash
sudo grep -E '^\w+:\$[0-9a-z]+\$' /etc/shadow
```

The regex matches lines where the second field starts with `$` (the hash marker). Accounts locked with `*` or `!` have no valid hash and will never crack.

---

### Format of `/etc/shadow`

Each line has 9 colon-delimited fields:

```
username:$algorithm$salt$hash:lastchange:min:max:warn:inactive:expire:reserved
```

The password field (`$algorithm$salt$hash`) breaks down as:

| Component    | Example             | Meaning                                      |
|-------------|---------------------|----------------------------------------------|
| Algorithm ID | `$6$`               | SHA-512                                      |
| Salt         | `rounds=5000$xyz`   | Random value preventing rainbow table attacks |
| Hash         | `[long base64 str]` | SHA-512(salt + password)                     |

**Common algorithm IDs:**

| ID   | Algorithm                           |
|------|-------------------------------------|
| `$1$` | MD5                                |
| `$5$` | SHA-256                            |
| `$6$` | SHA-512                            |
| `$y$` | yescrypt (modern default on newer distros) |

> 📖 Reference for algorithm codes: [[Passlib Modular Crypt Format](https://passlib.readthedocs.io/en/stable/modular_crypt_format.html)](https://passlib.readthedocs.io/en/stable/modular_crypt_format.html)

The `$6$` prefix in the shire lab's shadow file indicates **SHA-512**.

---

### Using `unshadow`

`unshadow` merges `/etc/passwd` and `/etc/shadow` into a single file that John the Ripper can consume:

```bash
unshadow /etc/passwd /etc/shadow > unshadowed.txt
```

The resulting format looks like:

```
username:$6$salt$hash:UID:GID:GECOS:/home/user:/bin/bash
```

John needs both the username and the hash together in this combined format to operate correctly.

---

### Cracking with John the Ripper (JtR)

```bash
# Wordlist attack (most common approach)
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt

# Explicitly specify SHA-512 format
john --wordlist=/usr/share/wordlists/rockyou.txt --format=sha512crypt unshadowed.txt

# Use a custom/mangled wordlist (e.g., from Week 5)
john --wordlist=frodo.mangled.txt unshadowed.txt

# View cracked passwords after a run
john --show unshadowed.txt
```

**Tips:**
- If JtR spins for 30+ minutes, your wordlist is too large or doesn't contain the password. Trim it down or switch to a more targeted list — the same mangled wordlists from Week 5 work well here.
- JtR caches cracked results in `~/.john/john.pot`. Use `--show` to retrieve them at any time.
- Press any key while JtR is running to see current status.

---

### Cracking with Hashcat

Hashcat is generally faster than JtR, especially with GPU acceleration. The suggested syntax for SHA-512 Linux hashes:

```bash
hashcat -m 1800 -a 0 unshadowed.txt /usr/share/wordlists/rockyou.txt -o cracked.txt
```

**Parameter breakdown:**

| Flag         | Value              | Meaning                                         |
|-------------|--------------------|-------------------------------------------------|
| `-m 1800`   | SHA-512 (`$6$`)    | Hash mode — must match the algorithm in shadow  |
| `-a 0`      | Dictionary attack  | Attack mode                                     |
| `-o cracked.txt` | Output file   | Where cracked results are written               |

To verify a mode number: `hashcat -h | grep 1800` → outputs `sha512crypt $6$, SHA512 (Unix)`

**Algorithm ID to Hashcat mode mapping:**

| Shadow prefix  | Hashcat `-m` flag |
|---------------|-------------------|
| `$1$` (MD5)   | `-m 500`          |
| `$5$` (SHA-256) | `-m 7400`       |
| `$6$` (SHA-512) | `-m 1800`       |
| `$y$` (yescrypt) | `-m 15900`     |

**Useful runtime commands:**
- Press `s` for status while cracking
- Press `q` to quit
- Cracked hashes appear in `cracked.txt` in the format `hash:plaintext`

---

## Deliverable 9 — Password Reflections

This lab made the fragility of passwords concrete in a way that theory doesn't. When you have the shadow file, cracking isn't a question of *if* — it's a question of how long your wordlist takes.

**Challenges encountered:** Getting the JtR wordlist sizing right was the trickiest part. Running a broad wordlist against SHA-512 hashes on a Kali VM with no GPU is painfully slow. The fix — trimming down to targeted mangled lists from the Week 5 cewl/rsmangler workflow — translates directly here. Specificity beats scale every time.

**What wasn't immediately obvious:** The relationship between the `$6$` prefix in the shadow file and the `-m 1800` flag in hashcat isn't intuitive. The algorithm identifier in the shadow file and the hashcat mode number are completely separate naming schemes for the same algorithm. It's easy to run hashcat against the wrong mode and get zero results with no real error message. The [[Passlib reference](https://passlib.readthedocs.io/en/stable/modular_crypt_format.html)](https://passlib.readthedocs.io/en/stable/modular_crypt_format.html) is the cleanest resource for mapping between them.

**On password generators and managers:** This lab makes a compelling case for both. Every hash cracked in this exercise came from a password rooted in personal information — character names, places, hobbies scraped straight from a biography page. A password manager generates strings like `T#9kLmvX2@wq` that don't appear in any wordlist and can't be constructed from a cewl crawl of your online presence. The Week 5 attack only worked because users chose memorable, personal passwords. A randomly generated 16-character password would have survived the same wordlist approach entirely intact, and even a direct SHA-512 crack against rockyou wouldn't touch it.

The broader lesson: password reuse combined with personal information is catastrophic. One compromised system with weak shadow hashes cascades into every account sharing the same password — exactly what the loot table from Deliverable 7 maps out for future exploitation.