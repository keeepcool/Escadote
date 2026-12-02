# Escadote dual PCIe riser
Cooler/cuter riser for Lenovo 8th/9th gen Tiny5 PCs

First of all, all this work was only possible due to [@a-little-wifi] (https://github.com/a-little-wifi) TinyRiser project: https://github.com/a-little-wifi/Tinyriser

Exposes the x8 and x4 PCIe links in the riser slot, in the form of a PCIe x16 slot and an open ended PCIe x8 slot, x8 and x4 eletrically connected respectively.

The x8 link comes from the CPU and was meant for GPU equipped models, while the x4 link comes from the PCH and was meant for the Thunderbolt and NIC equipped models. Lenovo made two different risers for these configurations, only using one link at a time, but this riser gives you both PCIe links at once! The two links are completely independent and are able to function at the same time.


Using this riser, you can install two low profile PCIe card, this riser will prevent you from installing the stock cover, I run mine cover-less, if you make a custom 3D printed cover, ping me back.

Doesn't require any modifications to the motherboard, just works plug and play (no bifurcation/lane reversal).

I've successfully tested this riser on my own M720q where it works 100% perfectly with x1, x4, x8 and x16 cards, and it will work just as well on the other machines that share this motherboard, the M920q, M920x and P330 Tiny.

Currently I'm using it on my M720q with an Intel ARC A310 and a LSI 9300-8i HBA.

The v2 design includes a fan header that can be used in multiple ways:

- 12V no PWM
- 12V with PWM
- Voltage controlled speed

The last 2 modes require some kind of fan controller module plugged into the provided header. This has not been designed yet, but the possibility exists.

<img src='images/escadote_front.png' width=80%/>

> Front side render of the PCB. I don't have a 3D model for the m.2 slot but you can see the footprint for it

<img src='images/escadote_back.png' width=80%/>

> Back side render of the PCB.


Compatible with M720q, M920q, M920x and P330 Tiny, as well as the NEC rebranded versions of those.  
**Don't stick it in an M910x or P320 Tiny, it will physically fit but the pinout is not compatible.**

Currently in version 1.0


## Parts list:
| part                | model                  | link                                                                                     |
|---------------------|------------------------|------------------------------------------------------------------------------------------|
| PCIe slot x16       | UMAX 3183-10203P1T     | https://www.lcsc.com/product-detail/Card-Edge-Connectors_UMAX-3183-10203P1T_C404116.html |
| PCIe slot x8        | FOXCONN 2EG04927-D2D-DF| https://www.lcsc.com/product-detail/C467014.html                                         |
| Screwpost           | YIYUAN SMTSOM340BTR    | https://www.lcsc.com/product-detail/Other-nuts_YIYUAN-SMTSOM340BTR_C5301786.html         |

Any 1206 25V 10uF or higher caps will work, you can even leave them unpopulated.

## JLC PCB ordering details:

Make sure you select the correct stackup at JLCPCB or this may not work at all.

<img src='images/pcb_order_details.png' width=80%/>

> Screenshot of the JLC PCB order settings used for TinyRiser

# Attribution
If you distribute this design or use this design to create a derivative design, you must keep attribution to this original design, in addition to following the terms in the license
