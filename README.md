# <img src="images/logo.png" width="200" style="image-rendering: pixelated"/>

> [!WARNING]
> The Wishmaker Dongle is only compatible with certain devices. See [COMPATIBILITY.md](https://github.com/aestellic/WishmakerDongleFirmware/blob/main/COMPATIBILITY.md) in the firmware repo for more info.

The Wishmaker Dongle is an accessory for your GBA which injects multiboot ROMs via link cable.

With it, you can do stuff like [shiny hunt Jirachi without being tethered to a Gamecube](https://bsky.app/profile/cozydelaney.standingintheodds.com/post/3mt42ccd4bk23), boot [Poké Transporter GB](https://github.com/Striaton-Lab-Team/Poke_Transporter_GB), and even [connect your GBA to the internet](https://gblink.io/)!

<img src="images/pcb/pcb_front.png" width="300"/> <img src="images/pcb/pcb_back.png" width="300"/>

If you'd like to buy one and are located in the USA, you can visit my store [here](https://store.aestellic.dev/product/wishmaker-dongle). Otherwise, please see [MANUFACTURING.md](MANUFACTURING.md) for how to build one yourself!

# Usage
See [SETUP.md](https://github.com/aestellic/WishmakerDongleFirmware/blob/main/SETUP.md) in the firmware repo.

# F.A.Q.
How does this differ from the GB-Link?

- While the GB-Link needs to be connected to a computer/phone to work, the Wishmaker Dongle draws power directly from the GBA. This lets the Wishmaker Dongle work without plugging into any external devices!

What the heck is a multiboot?

- It's a small GBA program that can be sent over the link cable. This is the same system that multiplayer games which only required one cartridge use. It's also used for a lot of Pokémon distributions!

Where can I get these multiboots?

- See [here](https://github.com/aestellic/WishmakerDongleFirmware/blob/main/SETUP.md#where-do-i-get-multiboot-roms).

How many multiboots can the dongle store at once?

- Three multiboots can be stored at once on the dongle. There is a switch on the dongle that determines which multiboot will be sent.

How did you make this?

<img src="images/autism.png" width="300"/>


# Credits
This project would not have been possible without the following people:
- [cozydelaney](https://bsky.app/profile/cozydelaney.standingintheodds.com), who designed the logo and provided so much emotional support <3
- [Ashton Herron (Starlark)](https://github.com/starlarkus), who guided me through the planning stages of the Wishmaker Dongle.
- [Bucket Mouse](https://github.com/MouseBiteLabs), who helped with choosing components and designing the schematic and PCB.
- wheat jerm, who helped with designing the schematic and PCB.
- [The GB-Link Team](https://gblink.io/), who created the incredible GB-Link and [GB-Link firmware](https://github.com/GB-Link/GBLink-Firmware).
- [loopj](https://github.com/loopj/gba-link-port), who created the footprint and 3D model for the male GBA link cable connector.
- [zaksabeast](https://github.com/zaksabeast/Portable-Pico-Multibooter), who served as the inspiration and foundation for this project
> Note: the Wishmaker Dongle is not endorsed by zaksabeast in any way, shape, or form.

# License
This project is fully open sourced under the [MIT License](LICENSE).

# Technical References
See [MANUFACTURING.md](MANUFACTURING.md) and [SCHEMATIC.pdf](SCHEMATIC.pdf)

# Disclaimers
- Both the hardware and software used in this project is provided as-is, without any warranty. While the Wishmaker Dongle has been tested for proper functionality, the seller is not liable for any damages arising from usage of this device to itself or any device it connects to.
- This project is neither endorsed nor affiliated with Nintendo, The Pokémon Company, and Game Freak in any way, shape, or form.
- This device is neither designed to nor capable of circumventing any digital locks.
- This device is not capable of being used to load a commercial video game onto a Nintendo game console, due to the 256KiB multiboot ROM size limit.
- No copyrighted material is shipped with this device or its associated firmware.
- No confidential information was utilized in the creation of this project.
- To the extent of my knowledge, no generative AI was utilized in the creation of this project.

For any legal inquiries, please reach out to stella@aestellic.dev
