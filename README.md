# Edge Gateway

## Keyword

**Edge Gateway** (เกตเวย์ปลายขอบเครือข่าย)

---

## Definition

### English (Source 1 — AWS)
> "An edge gateway is a device that acts as an entry and exit point for data flowing between a local network and the internet or cloud. It sits at the edge of a network and provides routing, security, and protocol translation functions."

### English (Source 2 — Red Hat)
> "An edge gateway is a network node that connects two disparate networks together and acts as an entry point into an enterprise or service provider core network. It provides connectivity, security enforcement, and data processing at the edge of the network."

### Thai (สรุปในแบบของตัวเอง)

Edge Gateway คือ **ประตูทางเข้าออกของข้อมูล** ที่อยู่ตรงขอบของเครือข่าย ทำหน้าที่เป็นตัวกลางระหว่างอุปกรณ์ IoT ในพื้นที่กับ Cloud กลาง — เหมือนด่านศุลกากรที่คอยตรวจสอบ แปลง และส่งต่อข้อมูลให้ถูกต้องก่อนส่งขึ้น Cloud 🌐

---

## Explanation (ขยายความ)

### Edge Gateway คืออะไร?

Edge Gateway เป็นอุปกรณ์หรือซอฟต์แวร์ที่ทำงานอยู่ที่ "ขอบ" (Edge) ของเครือข่าย ระหว่างอุปกรณ์ปลายทาง (เช่น Sensor, IoT Device) กับ Cloud หรือ Data Center กลาง มีบทบาทสำคัญในสถาปัตยกรรม Edge Computing

### 🏗️ ตำแหน่งใน Edge Computing Architecture

```
IoT Devices / Sensors
        ↓
  Edge Gateway  ← ตรงนี้
        ↓
  Edge Server
        ↓
  Cloud / Data Center
```

### ⚙️ หน้าที่หลักของ Edge Gateway

| หน้าที่ | รายละเอียด |
|---|---|
| **Protocol Translation** | แปลงโปรโตคอลระหว่าง IoT กับ Cloud |
| **Data Filtering** | กรองข้อมูลที่ไม่จำเป็นออกก่อนส่ง |
| **Security** | ตรวจสอบและป้องกันภัยคุกคาม |
| **Local Processing** | ประมวลผลข้อมูลเบื้องต้นก่อนส่ง Cloud |
| **Routing** | จัดการเส้นทางของข้อมูล |

### 🌍 ตัวอย่างการใช้งานจริง

- **Smart Factory** — รับข้อมูลจาก Sensor ในสายการผลิต ประมวลผลเบื้องต้น แล้วส่งขึ้น Cloud
- **Smart City** — รวบรวมข้อมูลจากกล้อง CCTV และ Sensor จราจร
- **Healthcare IoT** — รับข้อมูลจากอุปกรณ์ตรวจวัดสุขภาพผู้ป่วย

> "Edge Gateway คือหัวใจของ IoT Architecture ที่ดี มันช่วยลด Latency ลดภาระของ Cloud และเพิ่มความปลอดภัย โดยประมวลผลข้อมูลให้ใกล้กับแหล่งที่มาที่สุดเท่าที่จะทำได้"
> — *ChatGPT (OpenAI)*

> "ในยุคที่อุปกรณ์ IoT เพิ่มขึ้นอย่างรวดเร็ว Edge Gateway กลายเป็น Component สำคัญที่ช่วยจัดการปริมาณข้อมูลมหาศาล ลดค่าใช้จ่ายในการส่งข้อมูลขึ้น Cloud และทำให้ระบบตอบสนองได้เร็วขึ้น"
> — *Gemini (Google)*

---

## References

1. AWS — What is Edge Gateway — <https://aws.amazon.com/what-is/edge-computing/>
2. Red Hat — Edge Gateway explained — <https://www.redhat.com/en/topics/edge-computing/what-is-edge-computing>
3. ChatGPT (OpenAI) — <https://chat.openai.com>
4. Gemini (Google) — <https://gemini.google.com>

---

*[← Back to Profile](https://jittraporn928262-bit.github.io)*
