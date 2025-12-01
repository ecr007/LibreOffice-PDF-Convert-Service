# LibreOffice | PDF Convert | Service

## How to check the libre office version

**MAC**
/Applications/LibreOffice.app/Contents/MacOS/soffice --version

**LINUX**
libreoffice --version
soffice --version

## How to Install the Last Version Available for Ubuntu

```sh
sudo add-apt-repository ppa:libreoffice/ppa
sudo apt-get update
sudo apt-get install libreoffice
```

**Uninstall**

```sh
sudo apt-get purge libreoffice*
sudo apt-get autoremove --purge
sudo apt-get clean
```

**Check**

```sh
which libreoffice
which soffice
```


## Custom Font

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v

# If you use any custom fonts, upload them to:
/usr/share/fonts/truetype/custom/

# Then rebuild
sudo fc-cache -f -v

fc-list | grep -i "aptos\|calibri\|arial\|helvetica"
```

## Libre Office Service

```
unoconv -f pdf test.docx
```

Yes — running LibreOffice in **daemon (“listener”) mode** is the *correct and recommended* way to solve:

* ❌ second conversion failing
* ❌ “UNO connection lost”
* ❌ timeouts
* ❌ very slow conversions
* ❌ crashes on multiple requests

When you run LibreOffice **once**, in the background, and every unoconv request connects to it, the system becomes *very stable and extremely fast*.

Below is the **best-practice setup** for Ubuntu 18.04 + unoconv + LibreOffice 25.x.

---

# ✅ **1. Create a dedicated systemd service**

This will launch LibreOffice headless and keep it running.

Create the service:

```bash
sudo nano /etc/systemd/system/libreoffice-listener.service
```

Paste this:

```
[Unit]
Description=LibreOffice headless listener
After=network.target

[Service]
ExecStart=/opt/libreoffice25.8/program/soffice \
    --headless \
    --nologo \
    --nofirststartwizard \
    --norestore \
    --invisible \
    --nodefault \
    --accept="socket,host=127.0.0.1,port=2002;urp;"
User=root
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

> **Make sure the path matches your actual LibreOffice installation.**

Save & exit.

---

# ✅ **2. Start and enable the service**

```bash
sudo systemctl daemon-reload
sudo systemctl enable libreoffice-listener
sudo systemctl start libreoffice-listener
```

Check status:

```bash
sudo systemctl status libreoffice-listener
```

It should say **active (running)**.

---

# ✅ **3. Tell unoconv to use the running listener**

Unoconv automatically connects to the listener when present, but you can force it:

```bash
unoconv --connection 'socket,host=127.0.0.1,port=2002;urp;' -f pdf yourfile.docx
```

Or in PHP:

```php
exec("unoconv --connection 'socket,host=127.0.0.1,port=2002;urp;' -f pdf $filePath");
```

---

# ✅ **4. Test the speed (you will see a HUGE improvement)**

Run two conversions back-to-back:

```bash
time unoconv -f pdf test1.docx
time unoconv -f pdf test2.docx
```

❗ Result:
The second one should now be **instant**, with no crashes, no failures.

---

# ✅ **5. If unoconv still doesn’t find the listener**

You can force the listener port globally by creating a config file:

```bash
sudo nano /etc/unoconv.conf
```

Add:

```
connection = socket,host=127.0.0.1,port=2002;urp;
```

---

# ⭐ Why this fixes your problem completely

Without daemon mode, each unoconv call:

1. Launches LibreOffice
2. Loads Java & UNO
3. Converts your file
4. Shuts down

This is slow and crashes often.

With a **persistent headless listener**:

* LibreOffice stays running
* Every conversion is lightweight and stable
* No more “2nd request fails”
* No more timeouts
* PDF generation becomes 5–10× faster

This is how high-volume DOCX→PDF servers run.

---

# If you want, I can also provide:

✔ a watchdog service to auto-restart if it ever crashes
✔ a script that does batch conversions instantly
✔ optimized PHP code for calling unoconv safely

Just tell me!


