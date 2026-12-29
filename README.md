![One Air](assets/one-air.png)

# One Air

Connect an original Akai MPC One to 2.4 GHz Wi-Fi in standalone mode. Scan nearby networks, enter a password on the touchscreen and reconnect to a saved hotspot. No computer or SSH is needed after installation.

**[Download One Air 1.2.1 for MPC firmware 3.11](https://github.com/TeamRainless/one-air/releases/tag/v1.2.1)**

Choose **One-Air-3.11.zip** under Assets. The driver source ZIP is for developers. GitHub’s automatic source archives contain the public documentation and artwork.

## Check compatibility

| Component | Tested configuration |
| --- | --- |
| Hardware | Original MPC One, Gen 1, ARMv7 |
| Firmware | 3.11 with kernel `6.18.65-az01-2026-11-23-rt9` |
| USB Wi-Fi | TP-Link TL-WN725N, Realtek RTL8188EU, USB ID `0bda:8179` |
| Network | 2.4 GHz personal hotspot with a shared password |

The launcher checks the exact kernel and USB ID. Other revisions of the same adapter may have different IDs. Enterprise authentication, captive portals and hidden networks are outside this release’s scope.

## Install on the SD card

1. Unzip **One-Air-3.11.zip**. Copy the following two folders to the card, merging their parent folders if they already exist. Keep any other plugins and launchers in place.
   - `Launchers/Enable Wi-Fi/`
   - `VST2 Plugins/One Air - VST - One Air/`
2. On the MPC, open **Preferences → Enhancements**. Enable **Enhancements**, **External Plugin Support** and **Launchers**.
3. Save your project. Reboot with the SD card and adapter inserted.

## Connect

1. **After each reboot**, press **MENU**, navigate past the regular mode pages and tap **Enable Wi-Fi** once. Allow a few seconds. There is no completion popup.
2. On a plugin track, choose **One Air** from the instrument list and open its editor. The utility produces no sound. Use the plugin to manage Wi-Fi. The MPC One’s native settings may still show only Ethernet.
3. Tap **Scan** and select a network. Use the arrows to change pages.
4. For a new secured network, the keyboard opens automatically. Use **Shift** for one uppercase character or **#+=** for symbols. Tap **Connect** to submit or **Cancel** to clear the entry and return.
5. For a saved or open network, select it and tap **Connect**. Select a connected network to see **Disconnect**. Disconnecting retains the saved network.

The MPC’s ConnMan service can store credentials. The plugin masks password entry. A connected network may not have internet service, and Ethernet can remain the preferred route when plugged in.

## Troubleshooting

- **Missing plugin or tile** — Check that both parent folders are at the card root. Reopen MENU and restart the MPC after saving. Use the SD card for both components.
- **No Wi-Fi** — Check `Launchers/Enable Wi-Fi/enable-wifi.log` on the card. If the card is read-only, the fallback log is `/tmp/one-air-enable.log`. After unplugging the adapter, reboot with it attached and run the launcher again.
- **No matching networks** — Enable 2.4 GHz on the router or hotspot. Try WPA2-Personal and scan again.

Save work before loading kernel drivers. The launcher checks module and firmware hashes, temporarily changes the firmware search path and relaxes LoadPin while loading the drivers, then restores those settings. It makes no automatic startup changes. Kernel modules stay loaded until reboot.

## Remove

Delete only the two One Air folders listed above and reboot. This does not erase network profiles saved by the MPC.

## Credits and distribution

One Air is a free, closed-source plugin by TeamRainless. The installer includes separate Linux modules, unmodified Realtek firmware and license notices. See [driver notices](DRIVER-NOTICES.txt) and the [inMusic SDK notice](SDK-NOTICE.txt). Independent community project, unaffiliated with Akai Professional, inMusic, TP-Link or Realtek.
