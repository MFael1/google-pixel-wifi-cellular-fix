# 📶 Google Pixel Wi-Fi & Cellular Conflict Fix

A permanent, root-based solution for the bug where **Wi-Fi stops working when a SIM card is active** on Google Pixel phones in certain countries.

---

## The Problem

When traveling to or living in certain countries that are restricted by Google (such as Syria, and potentially others), Google Pixel phones experience a critical bug:

- Wi-Fi **works perfectly** with no SIM card inserted or in Airplane Mode.
- The moment a **SIM card is active** and connected to a local carrier, **Wi-Fi completely stops working** — it either won't connect, keeps disconnecting, or shows "connected" with no internet.
- Removing the SIM card or enabling Airplane Mode **instantly restores** Wi-Fi functionality.

This makes the phone nearly unusable for daily tasks, since you're forced to choose between cellular service and Wi-Fi — you can't have both.

### Symptoms Checklist

If you're experiencing this bug, you'll likely recognize most of these:

- Wi-Fi drops or refuses to connect whenever your SIM is active.
- Wi-Fi works fine in Airplane Mode (with Wi-Fi manually toggled back on).
- Wi-Fi works fine when the SIM card is physically removed.
- The problem started when you entered a specific country or inserted a local SIM.
- Toggling Wi-Fi, resetting network settings, and factory resets do **not** fix it.

---

## The Cause

When your phone connects to a cellular network, Android automatically sets the **Wi-Fi regulatory domain** (country code) based on your carrier's location. This country code controls which Wi-Fi channels and frequencies your phone is allowed to use.

In countries that are restricted at the system level by Google, this process fails. The phone either receives an invalid or blocked country code, which causes the Wi-Fi driver to enter a broken state. The Wi-Fi hardware essentially doesn't know which frequencies it's allowed to operate on, so it shuts down.

**The fix is simple:** manually force the Wi-Fi country code to a known-good value (like `US`), bypassing the broken automatic detection. This command requires superuser privileges, which is why **root access is required**.

---

## ⚠️ Disclaimer & Warning

> **This solution REQUIRES an unlocked bootloader and ROOT access via Magisk.**
>
> - Unlocking your bootloader will **WIPE ALL DATA** on your device. Back up everything first.
> - Rooting your device may void your warranty and carries inherent risks.
> - Proceed entirely at your own risk. The author is not responsible for any damage, data loss, or other issues that may arise.

---

## Prerequisites

Before you begin, make sure you have:

1. A Google Pixel phone experiencing the issue described above.
2. **Bootloader unlocked** — If you haven't done this yet, follow the [official guide on source.android](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking).
3. **Magisk installed** (for root access) — Follow the [official Magisk installation guide](https://topjohnwu.github.io/Magisk/install.html).
4. **A terminal emulator app** — [Termux](https://f-droid.org/en/packages/com.termux/) (recommended, available on F-Droid).
5. **A root-enabled file manager** — [MiXplorer](https://mixplorer.com/) or [Solid Explorer](https://play.google.com/store/apps/details?id=pl.solidexplorer2) (for Part B).

---

## The Fix

### Step 1: Open a Root Shell

Open Termux (or any terminal emulator app) and request superuser access:

```bash
su
```

Grant permission when the Magisk prompt appears.

### Step 2: Force the Wi-Fi Country Code

Run the following command:

```bash
cmd wifi force-country-code enabled US
```

### Step 3: Done. Enjoy Your Wi-Fi. 🎉

That's it. **One command.** Your Wi-Fi should immediately come back to life and work alongside your cellular connection — the way it always should have.

> **⚠️ Important:** This fix resets every time you reboot your phone. After a restart, you'll need to open Termux and run the two commands above (`su`, then `cmd wifi force-country-code enabled US`) again. If you don't want to do this manually every time, follow the optional section below to make it fully automatic.

---

### (Optional) Make It Permanent — Auto-Fix on Every Boot

If you want the fix to apply automatically every time your phone starts up, you can create a simple boot script that runs the command for you.

1. Open your root-enabled file manager and navigate to:

   ```
   /data/adb/service.d/
   ```

2. Create a new file in this directory named:

   ```
   wifi_country_fix.sh
   ```

3. Open the file in a text editor and paste the following:

   ```bash
   #!/system/bin/sh
   # Fix: Force Wi-Fi country code on boot
   # Wait for the system to fully boot before applying
   sleep 30
   # Set Wi-Fi country code to bypass the blocked region issue
   cmd wifi force-country-code enabled US
   ```

4. Save the file.

5. Go back to Termux and make the script executable:

   ```bash
   su
   chmod +x /data/adb/service.d/wifi_country_fix.sh
   ```

6. **Reboot your phone.** The fix will now apply automatically on every boot. You never have to think about it again.

> **Note:** The `sleep 30` delay gives the system time to fully initialize before applying the fix. If you notice Wi-Fi doesn't work for the first ~30 seconds after a reboot, this is normal and expected. You can adjust the delay (e.g., `sleep 15` or `sleep 45`) depending on how fast your device boots.

---

## How to Reverse the Fix

If you ever want to undo this:

1. Delete the script file at `/data/adb/service.d/wifi_country_fix.sh`.
2. Reboot your phone.

The phone will return to its default behavior.

---

## FAQ

**Can I use a different country code instead of `US`?**

Yes. You can use any valid [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code (e.g., `GB`, `DE`, `JP`, `FR`). The code `US` is recommended because it's broadly compatible and enables the widest range of Wi-Fi channels.

**Will this survive an Android OTA update?**

As long as you maintain root access after the update (by following Magisk's post-OTA instructions), the script in `/data/adb/service.d/` will persist and continue to work.

**Does this affect my cellular connection?**

No. This only changes the Wi-Fi regulatory domain. Your cellular connection, calls, and mobile data are completely unaffected.

**Do I need to redo this if I travel to a different country?**

No. Once the country code is forced, it stays fixed regardless of what cellular network you connect to. The forced code overrides the automatic detection globally.

**I applied the command but Wi-Fi still doesn't work. What now?**

Try toggling Wi-Fi off and on after running the command. If it still doesn't work, try a different country code (e.g., `GB` or `DE`). If nothing works, the issue on your device may have a different root cause.

---

## Confirmed Working On

| Device | Android Version | Country | Reported By |
| --- | --- | --- | --- |
| Pixel 8 Pro | Android 16 | Syria | [@MFael1](https://github.com/your-github-username) |

> **Tested this fix successfully?** Open an [issue](../../issues) or submit a pull request to add your device, Android version, and country to this table. This helps others know the fix works for their setup.


## Contributing

If this guide helped you, please **⭐ star the repository** — it helps others find it.

Found a problem or have an improvement? [Open an issue](../../issues) or submit a pull request. Contributions are welcome.

---

## License

This project is licensed under the [MIT License](LICENSE).
