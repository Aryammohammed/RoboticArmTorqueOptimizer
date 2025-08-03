# RoboticArmTorqueOptimizer

---

## 📐 1. Arm Specifications

- Number of links: 3  
- Link lengths:  
  - Link1 = 15 cm = 0.15 m  
  - Link2 = 10 cm = 0.10 m  
  - Link3 = 4 cm = 0.04 m  
- Estimated weight per link: 0.3 kg  
- Payload at end-effector: 1 kg  
- Gravitational acceleration: 9.81 m/s²

---

## ⚙️ 2. Torque Calculation

### 🔩 Formula:
τ = m × g × r

- τ = torque (N·m)  
- m = mass (kg)  
- g = gravity  
- r = distance from joint to center of mass

### 🧮 Calculations:

| Joint   | Effective Mass (kg) | Distance (m) | Required Torque (N·m) |
|---------|----------------------|--------------|------------------------|
| Joint 1 | 2.9                  | 0.145        | ≈ 4.12                 |
| Joint 2 | 2.6                  | 0.07         | ≈ 1.79                 |
| Joint 3 | 2.3                  | 0.02         | ≈ 0.45                 |

---

## 🔍 3. Motor Selection Criteria

- Required torque ≤ motor torque output  
- Precision and control  
- Size and weight compatibility  
- Feedback capability  
- Compatibility with control board

---

## 🛠️ 4. Recommended Motors

| Joint   | Suggested Motor     | Max Torque (N·m) | Notes                              |
|---------|---------------------|------------------|-------------------------------------|
| Joint 1 | Dynamixel MX-64     | 6.0              | High performance, with feedback     |
| Joint 2 | Dynamixel MX-28     | 3.1              | Lightweight, ideal for mid joints   |
| Joint 3 | MG996R + gears      | ~1.0             | Budget-friendly, suitable for end   |

---

## 🧪 5. Can Motors Lift 2 kg Payload?

Yes — with proper gear ratios, the same motors can lift a 2 kg payload.

### Recalculated Torque:

| Joint   | Effective Mass (kg) | Distance (m) | Required Torque (N·m) |
|---------|----------------------|--------------|------------------------|
| Joint 1 | 2.9                  | 0.145        | ≈ 4.12                 |
| Joint 2 | 2.6                  | 0.07         | ≈ 1.79                 |
| Joint 3 | 2.3                  | 0.02         | ≈ 0.45                 |

---

## ✅ 6. Motor Capability Check

| Joint | Motor     | Required Torque | Available Torque | OK?  | Gear Ratio Recommendation |
|-------|-----------|------------------|------------------|------|----------------------------|
| 1     | MX-64     | 4.12 N·m         | 6.0 N·m          | ✅    | 1.5:1                      |
| 2     | MX-28     | 1.79 N·m         | 3.1 N·m          | ✅    | 1.2:1 (optional)           |
| 3     | MG996R    | 0.45 N·m         | ~1.0 N·m         | ✅    | 2:1 or 3:1                 |

---

## ⚠️ 7. Drawbacks of Gear Reduction

| Issue              | Impact                                  |
|--------------------|------------------------------------------|
| Reduced speed      | Slower movement due to gear ratio        |
| Increased noise    | Especially with low-quality gears        |
| Added bulk         | Larger and more complex design           |
| Higher power usage | More friction and energy loss            |
| Maintenance needed | Requires lubrication and tuning          |
| Loss of precision  | Backlash may affect accuracy             |

---

## 💡 8. Alternatives to Improve Performance

| Alternative                  | Benefit                                |
|-----------------------------|----------------------------------------|
| Stronger motors             | Eliminates need for gear reduction     |
| Planetary/harmonic gears    | High precision, low noise              |
| Lightweight arm materials   | Reduces required torque                |
| Better payload distribution | Less stress on joints                  |
| Brushless motors (BLDC)     | Efficient and cooler operation         |
| Smart control systems       | Dynamic load monitoring and adjustment |

## 🛒 9. Where to Buy the Recommended Servos

Here are links to purchase the servo motors used in this project:

| Motor               | Product Page                                                                 | Approx. Price |
|--------------------|------------------------------------------------------------------------------|---------------|
| **Dynamixel MX-64T** | [Robotis Official Store – MX-64T](https://www.robotis.us/dynamixel-mx-64t/) | $395.89 USD   |
| **Dynamixel MX-28T** | [Robotis Official Store – MX-28T](https://www.robotis.us/dynamixel-mx-28t/) | $285.89 USD   |
| **MG996R (2-pack)**  | [Amazon – MG996R Servo Motor](https://www.amazon.com/dp/B0DCK462XZ)          | ~$13 USD      |

> 💡 Prices may vary depending on region, seller, and availability.

🎨 Designed by Aryam
---
