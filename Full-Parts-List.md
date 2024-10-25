Here is a list of all components required to build a PiGun.

### Main Electronics

* [Raspberry Pi Zero W (or Pi Zero 2 W)](https://www.raspberrypi.com/products/raspberry-pi-zero-w/)
* [PiCamera V2.1 NoIR](https://www.raspberrypi.com/products/pi-noir-camera-v2/)
* IR-pass filters (940nm 6x6x1 mm)
* IR LEDs (940nm) x4
* [Heschen HS-1039 solenoid (24V, 25N)](https://www.amazon.de/-/en/Hechen-Electric-Magnet-HS-1039-DC24V/dp/B07MG3VFB9?pd_rd_w=FOZIA&content-id=amzn1.sym.3ca766ce-c047-4185-879c-93939bfa9ae4&pf_rd_p=3ca766ce-c047-4185-879c-93939bfa9ae4&pf_rd_r=0DDGQBBTYHA7QFKTY5PJ&pd_rd_wg=6HM9R&pd_rd_r=7d67977a-c395-4a26-91a8-303b45d609dd&pd_rd_i=B07MG3VFB9&psc=1&ref_=pd_bap_d_grid_rp_0_1_ec_pd_nav_hcs_rp_4_t)
* [LM2596 DC to DC Buck Converter](https://www.amazon.de/dp/B0823P6PW6?ref=ppx_yo2ov_dt_b_fed_asin_title)

> [!NOTE]
> * solenoid rod diameter should be 8mm - the second time I ordered the same items, they were slightly wider and the PiGun handle needed some sanding
> * the PiGun slide is designed to fit exactly this solenoid (assuming the manufacturer is not changing them)
> * Pi Zero W 2 works but requires a 32bit OS with the old camera stack (libMMAL)


### Cables

* [ArduCam sensor extension cable 200mm](https://www.arducam.com/product/200mm-sensor-extension-cable-for-raspberry-pi-v2-v3-support-working-on-raspberry-pi-and-jetson-nano/)
* [PiCamera stub ribbon connector for Pi Zero](https://thepihut.com/products/raspberry-pi-zero-stub-camera-cable-38mm)

* [CDR two-positions connectors x6, right-angle](https://www.digikey.fi/en/products/detail/adam-tech/CDR-02-GR/14114178?s=N4IgTCBcDa4AwFYDsBaAwgEQEormFA4jgHIYgC6AvkA)

* [CDH two-positions plugs x 6](https://www.digikey.fi/en/products/detail/adam-tech/CDH-02/14114137?s=N4IgTCBcDaIARgAwFYDsBaAwgEQBLsTHQDls4QBdAXyA)

* [CDH contact crimps (a lot)](https://www.digikey.fi/en/products/detail/adam-tech/CDH-C-G-R/14114146?s=N4IgTCBcDaIARgAwFYDsBaAwgEQBJfQHF0AlTAFXQDlsQBdAXyA)

* solid-core wires
* bundle wires

> [!NOTE]  
> One could use other connectors instead of the CDH, as long as they fit on the PCB and in the PiGun handle. Dupont should be avoided as they tend to disconnect with vibrations.


### Buttons & Switches

* [tactile switches 6x6x5mm x8](https://www.amazon.de/-/en/Tactile-Switches-Accessories-6X6X5MM-Breadboard/dp/B0CR1X5FSQ/ref=sr_1_6?crid=373BFUW0LE37E&dib=eyJ2IjoiMSJ9.q_68wg5yzHkeFB7VD2N1t2aA5Cewm10M2Dq1B6nRt9aVkUthweudOYMaImvZNkmirjLBzFxP-Y7Lueq4n1X5HLnMgA-0Wuw6YIuCk-uef1lNDUMhA0x8KOXSePZ6V27G3XfRdxXoXg4WNzy_XGKfyrinFtseUJiRQ0o0sDAKsG-Sc1_SK_xpF0qZ0tVvU_G9fxu3B71pRiIkyxLk4NUDoMvrHwobo8dwPP-X4ViNvxnOgEI0kIb6xMXqj3kkFmRM1-JszPFkN_KpYXMVDE3pK8M_h8VjlYv2tPWosvTO6zE.4zc4tKHNUYwdkCjyIO1OsxpZUt2DYvYVcBvQeAzbZnY&dib_tag=se&keywords=tactile+switches+6x6x5&qid=1729752282&s=industrial&sprefix=tactile+switches+6x6x5%2Cindustrial%2C79&sr=1-6)

* [springy lever switch button x1](https://www.amazon.de/-/en/InduSKY-Switch-Momentary-Roller-Action/dp/B08734MSDD/ref=pd_sbs_d_sccl_3_2/257-4973534-9248927?pd_rd_w=l51aS&content-id=amzn1.sym.f21ac083-61df-454e-aa6b-f34c98eb37f2&pf_rd_p=f21ac083-61df-454e-aa6b-f34c98eb37f2&pf_rd_r=GPVBKG0ZHNB639B0THPS&pd_rd_wg=GUs3X&pd_rd_r=01df725b-c890-4cef-9a97-e7218c62f271&pd_rd_i=B08734MSDD&psc=1)

> [!IMPORTANT]
> The handle has slots that exactly fit these buttons.

### PCBs

* [Elegoo perfboard 5cm x 7cm](https://www.amazon.de/dp/B0734XYJPM?psc=1&ref=ppx_yo2ov_dt_b_product_details) (if not buying the pre-made PCB)
* [Elegoo perfboard 3cm x 7cm](https://www.amazon.de/dp/B0734XYJPM?psc=1&ref=ppx_yo2ov_dt_b_product_details)

* [PCB screw connector (3 slots)](https://www.amazon.de/dp/B07Z7NTWXT?ref=ppx_yo2ov_dt_b_fed_asin_title)
* [DC female socket](https://www.amazon.de/dp/B089DXQDS9?ref=ppx_yo2ov_dt_b_fed_asin_title)

* male headers (4 single ones)
* female header for RPi (2x20 2.54mm pitch)
* IC socket (one dip 14 or one dip 4 and one dip 8)

* n-type MOSFET (high current)
* diode
* NE555 timer (dip 8)
* PC817 optocoupler (dip 4)
* three colored LEDs, 3mm diameter (recommended red, yellow and green)
* capactors:
  * 10 nF x1
  * 100 uF x1
* resistors:
  * 330 ohm x3
  * 220 ohm x3
  * 75 ohm x1
  * ...

* solid-core wires
* bundle wires

> [!IMPORTANT]  
> * actual resistor values might need to be adjusted
> * the PiGun handle is designed to fit exactly the PCBs listed here


### Screws

* M3 screws and nuts
* M2 screws and nuts


