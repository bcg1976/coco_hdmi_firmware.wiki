# Welcome to CoCo HDMI Cart firmware page.

## Firmware Releases

Latest release: 

[coco_hdmi_cart_29.uf2](https://github.com/bcg1976/coco_hdmi_firmware/blob/main/coco_hdmi_cart_24.uf2) - Adds Coco 1 font - Release 3

[coco_hdmi_cart_dragon_29.uf2](https://github.com/bcg1976/coco_hdmi_firmware/blob/main/coco_hdmi_cart_dragon_29.uf2) - First public dragon release - Release 3

NB: Dragon releases do not have any GIME support

Previous releases:

[coco_hdmi_cart_24.uf2](https://github.com/bcg1976/coco_hdmi_firmware/blob/main/coco_hdmi_cart_24.uf2) - Adds read--only Orchestra-90 support - Release 2

[coco_hdmi_cart_23.uf2](https://github.com/bcg1976/coco_hdmi_firmware/blob/main/coco_hdmi_cart_23.uf2) - Initial public release - Release 1 - First 5 carts

[coco_hdmi_cart_3.uf2](https://github.com/bcg1976/coco_hdmi_firmware/raw/refs/heads/main/coco_hdmi_cart_3.uf2) - Initial beta release

## How to update the firmware

A firmware update is straightforward. Undo the six screws from the back of the cartridge and remove the PCB. Plug a USB C cable into a computer and plug the other end of the USB cable into the USB connector on the cartridge while holding down the small tactile button to the left of the USB connection. The PCB should never be plugged into the Colour Computer while you do this procedure or you will damage the cartridge PCB. The cartidge will now mount like a USB key on your computer. Copy across the firmware you have downloaded from the firmware page. The cartridge will then unmount itself and is ready for reinstallation in it’s case then will be ready for use. 

<img width="204" height="153" alt="ad6f50fd-aef3-4b97-8269-3588cbcdc7b8" src="https://github.com/user-attachments/assets/05bfe69e-5b8f-4d05-8e42-ddceab0f12a5" />
<img width="153" height="204" alt="1b790b35-577d-4925-a40d-1228b4e5e9b8" src="https://github.com/user-attachments/assets/1c107b67-1c2b-4cde-993f-0147b0e39295" />
<img width="204" height="153" alt="69c8fe06-0ce2-4369-b124-d0d9e5e88fcf" src="https://github.com/user-attachments/assets/a22d3bd1-6be9-4f70-ac89-8db7a52e0cc6" />
<img width="153" height="204" alt="103ab888-93b6-41ee-8f81-cb00a7345dbc" src="https://github.com/user-attachments/assets/183521ed-72f7-49f7-8878-96595e169c39" />




## CoCo 2 Game Test Set

The following games cover the full range of modes that the Tandy Colour Computer 2 can run.

| Cart | What it exercises | What you should see |
| --- | --- | --- |
| Pooyan (26-3048) | PMODE 3, CG6, 128×192, four colors, green/yellow/blue/red | Blocky true colors. Border and wolves stay on that green set. |
| Zaxxon (Datasoft) | PMODE 4, RG6, 256×192, artifact colors, and SAM F moves every frame | Boot HDMI should match the composite picture, blue/orange/white. SW1 steps to flat green/black or buff/black, and the line still says RG6. Scroll should not tear or repeat a half-screen. |
| Dino Wars (Robert G. Kilgus) | CG3 pixels with SAM V6, so 128×192 of four-color pixels, plus the 6821 title | Playfield is full height, four colors. A 96-row picture stretched to fill the screen. Title stays green. |
| Mega-Bug (26-3076) | RG6 bytes with SAM V4 | 256×96, not a full 192.  |
| Cave Hunter (Mark Data) | Semigraphics-24: alpha bytes, graphics-sized SAM V, 64×192, eight colors plus black | Caves and text on one screen.  |

## CoCo 3 Test Set

Coming soon.

## Found a bug?

Do you have a game that doesn't work correctly? Please log a bug letting me know the machine, the software, your firmware version and the nature of the problem. Failing all that, email me here: [bradley.goldsmith@gmail.com](mailto:bradley.goldsmith@gmail.com?subject=CoCo_HDMI)


