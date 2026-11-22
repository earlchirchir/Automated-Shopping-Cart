# Automated Shopping Cart

A shopper-following smart shopping cart that bills items automatically by RFID. Final-year project for the BSc in Mechatronic Engineering at Jomo Kenyatta University of Agriculture and Technology (JKUAT), October 2017 to August 2018. Designed, built and tested with one other student; awarded Grade A.

## Project Gallery
| Smart Cart Front View | Smart Cart Side View |
| :---: | :---: |
| ![Cart Front](images/cart_front.jpg) | ![Cart Side](images/cart_side.jpg) |

| 3D CAD & Tracker Design | Custom PCB & Components |
| :---: | :---: |
| ![CAD Design](images/cart_3d_cad.jpg) | ![Mounted PCB](images/tracker_pcb_mounted.jpg) |

## How it works
- **Following:** the shopper carries a small ultrasonic tracker, synchronised with the cart over XBee radio. The cart follows within about 4 m while carrying up to 4 kg.
- **Safety:** ultrasonic and infrared proximity sensors stop the cart before it hits an obstacle.
- **Checkout:** an RFID reader (EM-18) identifies each item as it goes in and adds it to the bill automatically.

## Hardware
- Arduino Mega 2560 (main controller) and Arduino Uno
- XBee radios and a shopper-carried ultrasonic tracker
- Ultrasonic and infrared proximity sensors
- EM-18 RFID reader
- DC drive motors and custom-etched PCBs
