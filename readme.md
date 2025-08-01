# Aqua_IOT

Aqua_IOT is a real-time smart monitoring system designed to track water quality and usage in residential tanks in Matrouh, Egypt. It leverages an ESP32 to collect data from TDS, turbidity, and water flow sensors, processes the data using a Savitzky-Golay filter in Python, and presents it visually in a Flutter-based mobile application.

## Why I Built It

Water scarcity is a critical problem in regions like Matrouh, which do not have direct access to the Nile. I built Aqua_IOT to reduce water waste, ensure clean drinking water, and promote responsible consumption through real-time data visualization, smart alerts, and trend analysis.

---

## Images

- ![alt text](Pictur7e61.png)
- ![alt text](i1.jpg)
- ![alt text](i2.jpg)  
- ![alt text](i3.jpg)
- ![alt text](i4.jpg)
---

##  Bill of Materials (BOM)

| #  | Component                            | Description                                  | Price (USD) | Link |
|----|--------------------------------------|----------------------------------------------|-------------|------|
| 1  | Raspberry Pi Zero 2 W                | High-quality Wi-Fi + Bluetooth MCU           | $14.40      | [Link](https://thepihut.com/products/raspberry-pi-zero-2) |
| 2  | Breadboard (830 pts)                 | Larger, reusable prototyping board           | $5.95       | [Link](https://www.adafruit.com/product/239) |
| 3  | High-Density Jumper Wire Set         | Extra long, high-quality wires               | $10.00      |  |
| 4  | Gravity TDS Sensor V2                | Accurate water quality monitoring            | $14.90      | [Link](https://www.dfrobot.com/product-1662.html) |
| 5  | Gravity Analog Turbidity Sensor V1.0 | Stable and waterproof turbidity sensor       | $13.70      | [Link](https://www.robotshop.com/products/gravity-analog-turbidity-sensor) |
| 6  | YF-S201 Water Flow Sensor            | Durable brass body for accurate measurement  | $7.90       | [Link](https://www.ram-e-shop.com/shop/sen-fs300a-water-flow-fs300a-water-flow-meter-sensor-g3-4-flow-range-1-60l-min-7050) |
| 7  | Polypropylene Case with IP65 Sealing | Waterproof enclosure                         | $15.50      | [Link](https://www.amazon.eg/-/en/Waterproof-Electrical-Plastic-230x300cmx130cm-CP5001) |
| 8  | 0.96" OLED Display (128x64 I2C)      | Visualizes readings locally                  | $5.00       | [Link](https://thepihut.com/products/oled-display-module-0-96-inch-i2c-iic-128x64) |
| 9  | 18650 Lithium Battery Pack (2S 7.4V) | Rechargeable backup power                    | $12.00      | [Link](https://www.adafruit.com/product/353) |
| 10 | TP4056 Charging & Protection Module  | Battery charging with safety features        | $23.00      | [Link](https://www.amazon.eg/-/en/Device-Protector-Voltage-Protective-TOVPD1-63-EC/dp/B0DC113DWS) |
| 11 | Boost Converter (5V output)          | Power conversion to 5V                       | $3.50       | [Link](https://www.pololu.com/product/2117) |
| 12 | Waterproof Cable Glands (10-pack)    | Safe cable routing                           | $34.00      | [Link](https://www.amazon.eg/-/en/Waterproof-Cable-Glands-PG-Nylon/dp/B0DXLBNCZX) |
| 13 | Premium Power Adapter (12V/24V)      | Stable wall power                            | $43.00      | [Link](https://www.amazon.eg/-/en/ELECDON-Charger-Aluminum-Adapter-Motorcycle/dp/B09V5CSTX3) |
| 14 | Relay Module (4-channel)             | Optional pump/valve control                  | $9.00       | [Link](https://www.ram-e-shop.com/shop/kit-relay-esp-4-esp8266-wifi-4-relay-module-7641) |
| 15 | MicroSD Card Reader                  | For local data logging                       | $39.50      | [Link](https://www.amazon.eg/-/en/Reader-iPhone-Camera-Adapter-MicroSD/dp/B0D4MC6XBK) |
| 16 | 64GB MicroSD Card                    | Long-term storage                            | $19.00      | [Link](https://www.amazon.eg/-/en/SanDisk-Extreme-Mirrorless-Lifetime-Warranty/dp/B09X7DY7Q4) |
| 17 | PH Sensor Kit (Optional)             | Extended water quality insights              | $39.50      | [Link](https://www.dfrobot.com/product-1782.html) |

**Total**: **$298.50**

---

