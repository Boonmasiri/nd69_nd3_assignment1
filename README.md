# **คู่มือเริ่มต้น Intelligent Industrial Solution Developer with Digital Twins and AI(KMUTT ND69 — ND03: Week 01–03)**

> **คำแนะนำการใช้งานไฟล์นี้บน GitHub:** แนะนำให้วางไฟล์นี้ไว้ที่โฟลเดอร์ `nd3/docs/` (เช่น `nd3/docs/GUIDE-WEEK01-03.md`) เพื่อให้พาธรูปภาพแบบสัมพัทธ์ (Relative Path) แสดงผลได้ถูกต้องโดยอัตโนมัติ

---

## **1\. ชื่อคู่มือและคำอธิบาย**

* **ข้อมูลจาก Repository:** คู่มือนี้อ้างอิงจากหลักสูตร **KMUTT ND69** สายการเรียนรู้ **ND03 — Automation & Robotics** (ชื่อเต็มในตารางเรียนคือ *Smart Industrial Solutions Developer with Digital Twins and AI*) มุ่งเน้นการเปลี่ยนผ่านจากระบบควบคุมอุตสาหกรรมแบบดั้งเดิม สู่สถาปัตยกรรมซอฟต์แวร์ตัวกลางแนวคิดเดียวกับ ROS และระบบฝาแฝดดิจิทัล (Digital Twin) ครอบคลุมเนื้อหาตั้งแต่การปูพื้นฐานแนวคิดใน `week01–week02` ไปจนถึงการลงมือรันระบบจริงบนคอมพิวเตอร์ส่วนบุคคลด้วยแพลตฟอร์ม `robotos` ใน `week03`  
* **คำอธิบายเสริม:** เนื้อหาออกแบบให้ผู้สนใจทั่วไปที่ไม่มีพื้นฐานหุ่นยนต์มาก่อนสามารถเรียนรู้ไล่ระดับจากแนวคิดพื้นฐาน คำศัพท์สำคัญ ไปจนถึงการทดลองรันโปรแกรมจำลองเครื่องจักรและฝาแฝดดิจิทัลแบบวงปิด (Closed-loop) ได้ด้วยตนเองบนคอมพิวเตอร์เครื่องเดียวโดยยังไม่ต้องใช้อุปกรณ์ฮาร์ดแวร์จริง

---

## **2\. เป้าหมายการเรียนรู้**

เมื่อศึกษาและปฏิบัติตามคู่มือฉบับนี้จบ ผู้เรียนจะสามารถทำสิ่งต่อไปนี้ได้:

* **เข้าใจการเปลี่ยนผ่านทางสถาปัตยกรรม:** อธิบายความแตกต่างระหว่างระบบควบคุมแบบรอบสแกน (Scan Cycle) ในงานอุตสาหกรรมดั้งเดิม กับระบบกระจายศูนย์ที่ขับเคลื่อนด้วยเหตุการณ์ (Event-Driven Distributed System) ได้  
* **เลือกใช้รูปแบบการสื่อสารได้ถูกต้อง:** แยกแยะและเลือกใช้ช่องทางสื่อสารหลัก ได้แก่ Topic, Service, Action และ Parameter ให้เหมาะกับลักษณะงานแต่ละประเภทได้  
* **เข้าใจองค์ประกอบของ Digital Twin ที่แท้จริง:** อธิบายเงื่อนไขสำคัญของฝาแฝดดิจิทัล และแยกความแตกต่างออกจากภาพสามมิติหรือการจำลองทั่วไป (Simulation) ได้  
* **ใช้งานเครื่องมือและเขียนโปรแกรมเชื่อมต่อกราฟได้:** ติดตั้งและใช้งานคำสั่งพื้นฐานของ `robotos` เปิดหน้าต่างตรวจสอบกราฟบนเว็บเบราว์เซอร์ บันทึกและเล่นซ้ำข้อมูล (`.rbag`) รวมถึงรันสคริปต์ภาษา Python เพื่อสร้าง Mini Digital Twin เบื้องต้นได้

---

## **3\. ภาพรวม**

### **โครงสร้างการเรียนรู้ช่วง Week 01–03**

* **ข้อมูลจาก Repository:** เนื้อหาในโฟลเดอร์ `nd3/docs/` ช่วง 3 สัปดาห์แรกแบ่งออกเป็น 3 ระยะต่อเนื่องกัน ดังนี้:

| สัปดาห์ | โฟลเดอร์หลัก | หัวข้อประจำสัปดาห์ | รูปแบบการเรียนรู้ | ผลลัพธ์หลักที่ได้ |
| ----- | ----- | ----- | ----- | ----- |
| **Week 01** | `nd3/docs/week01/` | Introduction | บรรยายเปิดตัวผ่านสไลด์ Canva | เห็นทิศทางภาพรวมของสายงาน Automation, Robotics และอุตสาหกรรมเครื่องจักร |
| **Week 02** | `nd3/docs/week02/` | ROS-Style Middleware & Digital Twin | ศึกษาแนวคิดทฤษฎี 11 บทเรียน (ยังไม่มีการเขียนโค้ด) | ปรับกรอบความคิด (Mental Model) เรื่องกราฟ โหนด การสื่อสาร พิกัด TF, QoS และ Digital Twin |
| **Week 03** | `nd3/docs/week03/` | Hands-on with `robotos` | ปฏิบัติการ 7 เวิร์กชอปบนคอมพิวเตอร์เครื่องเดียว (ยังไม่ใช้บอร์ดจริง) | ติดตั้ง `robotos` รันโหนด Python ทดสอบ Pub/Sub, Service, Action, Parameter, `.rbag` และสร้าง Mini Digital Twin |

### **ส่วนที่ไม่พบหรือยังยืนยันไม่ได้จาก Repository**

จากการตรวจสอบไฟล์ทั้งหมดใน Repository พบข้อจำกัดและข้อมูลที่ต้องระบุให้ชัดเจนดังนี้:

* **เนื้อหารายละเอียดภายในสไลด์ของ Week 01:** ในโฟลเดอร์ `nd3/docs/week01/` มีเพียงไฟล์ `README.md` ที่ระบุที่อยู่สไลด์บรรยายภายนอกของ Canva (`canva.link/k6nsimyqdiyxlyn`) ไม่พบไฟล์เนื้อหาเอกสารสรุปคำบรรยายของสัปดาห์ที่ 1 เก็บไว้ใน Repository  
* **ความแตกต่างระหว่างตารางเวลาเรียนรวมกับเนื้อหาเอกสารจริง:** ไฟล์ตารางเรียนรวม `Schedule/ND3.md` ระบุหัวข้อสัปดาห์ที่ 2 และ 3 ไว้เป็นเครื่องมือ No-Code และการสื่อสารกับอุปกรณ์ IoT/Edge AI แต่เอกสารประกอบการสอนจริงใน `nd3/docs/week02/` และ `nd3/docs/week03/` เป็นเนื้อหาสถาปัตยกรรม ROS-style Middleware, Digital Twin และปฏิบัติการซอฟต์แวร์ `robotos` ด้วยภาษา Python คู่มือฉบับนี้จึงยึดเนื้อหาจริงที่มีอยู่ใน `nd3/docs/week01–week03` เป็นหลัก  
* **ฟีเจอร์ที่เป็นแนวคิดแต่ยังไม่เปิดให้ใช้งานในโค้ดสัปดาห์ที่ 3:** เอกสารระบุชัดเจนว่า **QoS Presets** (การตั้งค่าคุณภาพการส่งข้อมูล) ยังไม่ถูกเปิดให้เรียกใช้ใน Python SDK รุ่น `0.3.0` และระบบ **Physical TF Lookup** (การค้นหาการแปลงพิกัดตามเวลาจริง) เป็นแนวคิดของ ROS ที่ `robotos` รุ่นเวิร์กชอปยังไม่ได้พัฒนาใส่ไว้  
* **บอร์ดไมโครคอนโทรลเลอร์จริง (ESP32-S3):** ในขอบเขต `week01–week03` ยังไม่มีการต่อวงจรไฟฟ้าหรือแฟลชเฟิร์มแวร์ลงบอร์ดจริง โดยเอกสารระบุว่าบอร์ด ESP32-S3 จะเริ่มนำมาใช้ในสัปดาห์ถัดไป

---

## **4\. พื้นฐานที่ควรรู้**

### **4.1 คำศัพท์ฝั่งอุตสาหกรรมและสถาปัตยกรรมระบบ**

* **ข้อมูลจาก Repository:** เอกสารสัปดาห์ที่ 2 เปรียบเทียบโลกควบคุมเครื่องจักรเดิม (PLC, DCS, Fieldbus, SCADA) กับโลกหุ่นยนต์ยุคใหม่ที่ใช้ ROS, Middleware และ Digital Twin  
* **คำอธิบายเสริม (นิยามและตัวอย่างเข้าใจง่าย):**  
  * **PLC (Programmable Logic Controller) และ DCS (Distributed Control System):** คอมพิวเตอร์ควบคุมเครื่องจักรในโรงงาน ทำงานแบบ **Scan Cycle** คือวนลูป "อ่านค่าเซนเซอร์ ตามด้วยคำนวณเงื่อนไข แล้วสั่งงานเอาต์พุต" ซ้ำเป็นรอบๆ เหมือนยามที่เดินตรวจจุดเดิมทุกๆ 10 มิลลิวินาที  
  * **Fieldbus (เช่น Modbus, Profibus):** ระบบสายสื่อสารในโรงงานที่ตัวแม่ข่าย (Master) ต้องคอยไล่ถามอุปกรณ์ลูกข่าย (Slave) ทีละตัวตามลำดับ (Polling) แม้ค่าจะไม่ได้เปลี่ยนก็ตาม  
  * **SCADA (Supervisory Control and Data Acquisition) / HMI (Human-Machine Interface):** หน้าจอเฝ้าดูสถานะและกดสั่งงานเครื่องจักร แสดงค่าตัวเลขหรือไฟสถานะสดได้ แต่ไม่มีแบบจำลองพฤติกรรมไว้ทดลองล่วงหน้า  
  * **Middleware (มิดเดิลแวร์):** ซอฟต์แวร์ตัวกลางที่ทำหน้าที่เป็น "ระบบไปรษณีย์อัจฉริยะ" ช่วยให้โปรแกรมย่อยหลายๆ ตัวส่งข้อมูลหากันได้โดยไม่ต้องเขียนโค้ดผูกติดกันโดยตรง  
  * **ROS / ROS 2 (Robot Operating System):** มาตรฐานมิดเดิลแวร์ยอดนิยมระดับโลกสำหรับพัฒนาหุ่นยนต์ (เป็นชุดซอฟต์แวร์ตัวกลางและเครื่องมือสื่อสารที่รันอยู่บนระบบปฏิบัติการอีกชั้นหนึ่ง)  
  * **Digital Twin (ฝาแฝดดิจิทัล):** แบบจำลองดิจิทัลที่ผูกกับเครื่องจักรจริง **เฉพาะเครื่อง** มีการรับข้อมูลสถานะสดมาอัปเดตให้ตรงกับของจริงตลอดเวลา และสามารถทดลองหรือส่งคำสั่งย้อนกลับไปหาเครื่องจริงได้ (ต่างจาก **Simulation** ทั่วไปที่จำลองเหตุการณ์สมมติโดยไม่ได้เชื่อมข้อมูลสดจากเครื่องจริง)  
  * **IoT (Internet of Things) และ Edge AI:** อุปกรณ์ตรวจวัดที่เชื่อมต่อส่งข้อมูลได้ (IoT) และการนำโมเดลปัญญาประดิษฐ์ไปประมวลผลตัดสินใจอยู่บนตัวอุปกรณ์ปลายทางโดยตรง (Edge AI) ไม่ต้องรอส่งขึ้นคลาวด์

### **4.2 คำศัพท์ฝั่ง `robotos` และการเขียนโปรแกรม**

* **ข้อมูลจาก Repository:** เอกสาร `SYSTEM-OVERVIEW.md` และเวิร์กชอปสัปดาห์ที่ 3 แนะนำคำศัพท์สำคัญ ได้แก่ Node, Topic, Graph, Schema, Protobuf, Service, Action, Parameter, Lifecycle, Presence, `.rbag`, Runtime, Transport (Zenoh), CLI, SDK, FFI/ABI และ `venv`  
* **คำอธิบายเสริม (นิยามและตัวอย่างเข้าใจง่าย):**  
  * **Node (โหนด):** โปรแกรมขนาดเล็กที่รับผิดชอบหน้าที่เดียวอย่างอิสระ เช่น โหนดอ่านเซนเซอร์ โหนดแสดงผล หรือโหนดควบคุมมอเตอร์  
  * **Topic (ท็อปปิก) และ Pub/Sub (Publish/Subscribe):** ช่องกระจายข้อมูลที่มีชื่อกำกับ (เช่น `/machine/01/state`) ผู้ส่งจะ **Publish** (ประกาศข้อมูลลงช่อง) ส่วนผู้รับจะ **Subscribe** (กดติดตามช่อง) เปรียบเหมือนสถานีวิทยุที่ผู้ฟังกี่เครื่องก็เปิดรับฟังคลื่นเดียวกันพร้อมกันได้โดยผู้จัดไม่ต้องรู้จักผู้ฟัง  
  * **Graph (กราฟ):** แผนผังความสัมพันธ์ทั้งหมดของระบบที่แสดงว่าขณะนี้มีโหนดใดทำงานอยู่ และเชื่อมต่อรับ-ส่งข้อมูลกันผ่านช่องทางใดบ้าง  
  * **Message & Schema (ข้อความและสคีมา) / Protobuf (Protocol Buffers):** ข้อตกลงโครงสร้างข้อมูลที่มีชื่อฟิลด์และชนิดข้อมูลชัดเจน เช่น กำหนดว่าข้อมูล `Imu` ต้องมีฟิลด์ความเร่ง (`acceleration`) และเวลา (`timestamp_ns`) โดยใช้มาตรฐาน **Protobuf** ช่วยแปลงโครงสร้างข้อมูลให้โปรแกรมคนละภาษาอ่านเข้าใจตรงกัน  
  * **IMU (Inertial Measurement Unit):** เซนเซอร์วัดความเร่งเชิงเส้นและอัตราเร็วเชิงมุม (การเอียง/การหมุน/การสั่น)  
  * **CLI (Command-Line Interface):** การสั่งงานโปรแกรมด้วยการพิมพ์คำสั่งในหน้าต่าง Terminal หรือ PowerShell เช่น `robotos node list`  
  * **SDK (Software Development Kit) และ ABI / FFI (Application Binary Interface / Foreign Function Interface):** ชุดไลบรารีสำหรับให้นักพัฒนาเรียกใช้งานในภาษาต่างๆ (เช่น Python SDK) โดยเชื่อมกับแกนหลักของระบบผ่านหน้าต่างเชื่อมต่อระดับไบนารี (`librobotos_ffi`)  
  * **Virtual Environment (`venv`):** กล่องจำลองสภาพแวดล้อมภาษา Python แยกเฉพาะโปรเจกต์ เพื่อติดตั้งไลบรารีโดยไม่ปะปนกับระบบหลักของเครื่องคอมพิวเตอร์  
  * **Loopback (`127.0.0.1`):** ที่อยู่เครือข่ายจำลองภายในเครื่องตัวเอง ใช้เปิดดูหน้าเว็บ Inspector ([http\://127.0.0.1](http://127.0.0.1):4789) ภายในคอมพิวเตอร์เครื่องเดียวโดยไม่มีข้อมูลออกสู่อินเทอร์เน็ต

---

## **5\. อุปกรณ์และองค์ประกอบสำคัญ**

* **ข้อมูลจาก Repository:** ในช่วง `week01–week03` **ไม่ต้องใช้บอร์ดไมโครคอนโทรลเลอร์จริง ไม่ต้องต่อวงจร ไม่ต้องเชื่อมต่อเครือข่ายอินเทอร์เน็ต และไม่ต้องใช้คอมไพเลอร์แปลภาษา** ทุกอย่างรันจบภายในคอมพิวเตอร์พกพาเพียงเครื่องเดียว โดยแพ็กเกจที่จำเป็นถูกจัดเตรียมไว้ให้แล้วในโฟลเดอร์ `nd3/docs/week03/workshops/code/`

| องค์ประกอบ | รายละเอียดและรุ่นที่ระบุใน Repository | ตำแหน่งไฟล์ / แหล่งที่มา | หน้าที่ในระบบ |
| ----- | ----- | ----- | ----- |
| **คอมพิวเตอร์พกพา** | Windows (64-bit), macOS (Apple Silicon `arm64`), หรือ Linux (64-bit) | เครื่องของผู้เรียน | รันโหนดทั้งหมดผ่าน Local Transport ในเครื่องเดียว |
| **โปรแกรมเทอร์มินัล (Shell)** | Windows ต้องใช้ **PowerShell เท่านั้น** (ห้ามใช้ Git Bash); macOS/Linux ใช้ `bash` หรือ `zsh` | ติดตั้งมากับระบบปฏิบัติการ | ใช้รันคำสั่ง CLI และสคริปต์ Python |
| **Python Interpreter** | **Python เวอร์ชัน 3.10 ขึ้นไป** (บน Windows เรียกคำสั่ง `python`, บน macOS/Linux เรียกคำสั่ง `python3`) | ติดตั้งจาก `python.org` หรือ Package Manager | ภาษาหลักสำหรับเขียนและรันโหนดในเวิร์กชอป |
| **`robotos` CLI & Shared Library** | รุ่น `v0.3.0` แยกโฟลเดอร์ตามระบบปฏิบัติการ (`bin/robotos` และ `lib/librobotos_ffi.*`) | `nd3/docs/week03/workshops/code/robotos-v0.3.0-*/` | เครื่องมือตรวจสอบกราฟ บันทึกข้อมูล และเปิดหน้าเว็บ Inspector |
| **`robotos` Python SDK Wheel** | รุ่น `0.3.0` แยกไฟล์ตาม OS (`*-win_amd64.whl` สำหรับ Windows และ `*-py3-none-any.whl` สำหรับ macOS/Linux) คู่กับไลบรารี `protobuf` | `nd3/docs/week03/workshops/code/` | ให้สคริปต์ Python สามารถ `import robotos` เพื่อเข้าร่วมกราฟได้ |
| **Web Browser** | เว็บเบราว์เซอร์มาตรฐานบนเครื่อง | ติดตั้งมากับระบบปฏิบัติการ | เปิดหน้าต่าง Inspector UI ที่ [http\://127.0.0.1](http://127.0.0.1):4789 |

* **คำอธิบายเสริม:** การปูรากฐานซอฟต์แวร์ฝั่งคอมพิวเตอร์ (Host Graph) ให้แม่นยำในสัปดาห์ที่ 3 ช่วยให้เมื่อนำบอร์ดจริง **ESP32-S3** มาเชื่อมต่อผ่านโปรแกรมตัวแปลงสัญญาณ (Host Bridge) ในสัปดาห์ถัดไป โค้ดฝาแฝดดิจิทัลที่เขียนไว้จะสามารถรับข้อมูลจากเซนเซอร์จริงได้ทันทีโดยไม่ต้องรื้อโครงสร้างใหม่

---

## **6\. หลักการทำงาน**

### **6.1 สถาปัตยกรรมสองชั้นของ `robotos`: Runtime และ Transport**

* **ข้อมูลจาก Repository:** ทุกเวิร์กชอปใน `robotos` วางอยู่บนซอฟต์แวร์ 2 ชั้นที่แยกหน้าที่กันชัดเจน:  
  1. **Runtime (ชั้นสัญญาการสื่อสาร):** ไลบรารีที่โหนดโหลดขึ้นมาเพื่อกำหนดความหมายของการสื่อสาร ได้แก่ Topic, Service, Action, Parameter, Presence (สัญญาณชีพแจ้งสถานะว่าโหนดยังมีชีวิตอยู่) และการบันทึกไฟล์ `.rbag`  
  2. **Transport (ชั้นขนส่งข้อมูล):** กลไกส่งไบต์ข้อมูลข้ามโปรเซส โดยใช้ **Zenoh** เป็นค่าเริ่มต้น ความโดดเด่นคือ **ไม่ต้องเปิดเซิร์ฟเวอร์ตัวกลาง (Broker-less)** เมื่อรันโหนดใดๆ ขึ้นมา ระบบจะค้นหากันเองอัตโนมัติ (Peer Discovery) และเข้าร่วมกราฟเดียวกันทันที

### **6.2 กฎการเลือกใช้เครื่องมือสื่อสาร (Topic vs Service vs Action vs Parameter)**

* **ข้อมูลจาก Repository:** เอกสารบทที่ 04–05 ของ `week02` และ `SYSTEM-OVERVIEW.md` ของ `week03` สรุปเกณฑ์ตัดสินใจเลือกเครื่องมือสื่อสารไว้ดังนี้:

| รูปแบบ | ลักษณะการไหลของข้อมูล | งานที่เหมาะสม | กฎเหล็กในการใช้งาน |
| ----- | ----- | ----- | ----- |
| **Topic (Pub/Sub)** | ไหลต่อเนื่องทางเดียว (Stream) แบบส่งแล้วไม่รอคำตอบ (Fire-and-forget) กระจายให้ผู้รับได้หลายรายพร้อมกัน | ค่าเซนเซอร์ต่อเนื่อง (เช่น IMU 10 Hz), สถานะเครื่องจักรสด | ใช้เมื่อข้อมูลเป็นกระแสต่อเนื่อง ไม่มีใครต้องตอบกลับ |
| **Service** | ถาม 1 ครั้ง ตอบกลับ 1 ครั้ง (Request / Response) จบภายในเวลาสั้นๆ | รีเซ็ตตัวนับ, อ่านค่าสถานะ, สั่งสลับโหมดทำงานทันที | **ถ้างานไม่จบทันที ห้ามใช้ Service** เพราะจะทำให้ผู้เรียกค้างรอโดยไม่เห็นความคืบหน้า |
| **Action** | ส่งเป้าหมาย (`goal`) รับรายงานความคืบหน้าเรื่อยๆ (`feedback`) สั่งยกเลิกกลางคันได้ (`cancel`) และรับผลสรุป (`result`) | สั่งแขนกลเคลื่อนที่ไปจุดเป้าหมาย, รันรอบการผลิตที่ใช้เวลาหลายวินาทีหรือนาที | ใช้กับงานที่ใช้เวลานานและต้องเปิดทางให้สั่งหยุดฉุกเฉิน/ยกเลิกอย่างปลอดภัยได้ |
| **Parameter** | ค่าตั้งต้นที่มีโหนดเป็นเจ้าของโดยตรง ปรับเปลี่ยนขณะรันได้ (ต้องเปิดสิทธิ์ `set_allow_remote_params(True)` ก่อน) | ค่าเป้าหมาย (`setpoint`), ขีดจำกัดแจ้งเตือน (`threshold`), โหมดควบคุม (`mode`) | แยกออกจาก Topic ให้ชัด: Topic คือสัญญาณที่โลกเปลี่ยน ส่วน Parameter คือค่าตั้งที่คนจงใจปรับ |

### **6.3 การแยกชั้นเวลาจริง (QoS & Determinism) และวงจร Digital Twin**

* **ข้อมูลจาก Repository:**  
  * **การแยกชั้นควบคุมเวลาจริง:** ระบบ Pub/Sub บนเครือข่ายไม่ใช่ลูปควบคุมเวลาจริงแบบแข็ง (Hard Real-time) ลูปที่ต้องการความแม่นยำระดับมิลลิวินาทีต้องรันจบภายในโหนดหรือไมโครคอนโทรลเลอร์ตัวเดียว ส่วนมิดเดิลแวร์ใช้สำหรับประสานงานระดับบน (Soft Coordination) เช่น ส่งค่า Setpoint สลับโหมด หรือส่งข้อมูล Telemetry  
  * **หลักการทำงานของ Digital Twin ร่วมกับ Middleware:** เครื่องจักรจริงส่งสถานะลง Topic (State flows down) ส่วนฝาแฝดดิจิทัลทำหน้าที่เป็นโหนดผู้รับข้อมูล (Subscriber) ที่คอยซิงก์สถานะจำลอง (`mirror`) ให้ตรงกับเครื่องจริง และส่งคำสั่งผ่าน Topic คำสั่งแยกต่างหาก (Commands flow up) นำไปประยุกต์ทำ **Shadow Monitoring**, **Virtual Commissioning**, **Safe Command Preview** และการใช้ไฟล์บันทึก `.rbag` เล่นซ้ำเหตุการณ์ย้อนหลังได้

---

## **7\. ขั้นตอนทดลอง**

* **ข้อมูลจาก Repository:** การทดลองทั้งหมดใน `nd3/docs/week03/workshops/` เป็นการทดลองทางซอฟต์แวร์บนคอมพิวเตอร์เครื่องเดียว (ไม่มีการต่อวงจรไฟฟ้า) แบ่งเป็น 7 เวิร์กชอปเรียงตามลำดับจาก `01` ถึง `07` โดยทำงานอยู่ในโฟลเดอร์ `nd3/docs/week03/workshops/code/`

### **ขั้นตอนที่ 1: ตั้งค่า CLI และเปิดดูกราฟแรก (Workshop 01\)**

1. เปิดโปรแกรมเทอร์มินัล (ผู้ใช้ Windows **ต้องเปิด PowerShell เท่านั้น**) แล้วเข้าไปที่โฟลเดอร์แพ็กเกจของระบบปฏิบัติการตนเองภายใน `nd3/docs/week03/workshops/code/`  
2. เพิ่มพาธของโฟลเดอร์ `bin` เข้าสู่ตัวแปร `PATH` แล้วรันคำสั่งตรวจสอบ `robotos version`, `robotos doctor` และ `robotos ui`  
3. เปิดเทอร์มินัลหน้าต่างที่ 2 รันโปรแกรมตัวอย่าง `./examples/rust-publisher` (หรือ `.\examples\rust-publisher.exe` บน Windows) แล้วตรวจสอบโหนดและข้อความด้วย `robotos node list`, `robotos topic list` และ `robotos topic echo /robot/01/sensor/imu`  
* **ผลลัพธ์ที่ต้องได้:** `robotos version` แสดง `0.3.0`, `robotos doctor` ผ่านทุกการตรวจสอบ, หน้าเว็บ [http\://127.0.0.1](http://127.0.0.1):4789 แสดงโหนด `rs_publisher` เชื่อมกับท็อปปิก `/robot/01/sensor/imu` ทันที และเห็นข้อมูลไหลสดในเทอร์มินัล

### **ขั้นตอนที่ 2: ติดตั้ง Python SDK และรับ-ส่งข้อมูลผ่าน Topic (Workshop 02\)**

1. ย้ายกลับมาที่โฟลเดอร์ `nd3/docs/week03/workshops/code/` สร้างสภาพแวดล้อมจำลอง `.venv` เปิดใช้งาน แล้วติดตั้งไฟล์ `.whl` ที่ตรงกับระบบปฏิบัติการคู่กับแพ็กเกจ `protobuf`  
2. ทดสอบเวอร์ชัน SDK ด้วยการสั่งพิมพ์ค่า `robotos.Node.version()`  
3. เทอร์มินัลที่ 1 รันผู้ส่งข้อมูลจำลอง `02-sim_sensor.py` (ส่งข้อมูล `Imu` ความถี่ 10 Hz ลง `/machine/01/sensor/imu`) และเทอร์มินัลที่ 2 รันผู้รับข้อมูล `02-monitor.py`  
* **ผลลัพธ์ที่ต้องได้:** `robotos.Node.version()` แสดง `0.3.0` หน้าจอของ `02-monitor.py` แสดงค่า `acc.z=9.81` คงที่และค่า `gyro.x` สุ่มเปลี่ยนไปเรื่อยๆ และบนหน้าเว็บ Inspector เห็นโหนด `sim_sensor` เชื่อมไปยัง `monitor`

### **ขั้นตอนที่ 3: ทดสอบการสั่งงานแบบถาม-ตอบด้วย Service (Workshop 03\)**

1. เปิดใช้งาน `.venv` และ `PATH` (ใช้สคริปต์ช่วย `source ./env.sh` หรือ `. .\env.ps1` จากโฟลเดอร์ `code/`)  
2. เทอร์มินัลที่ 1 รัน `03-echo_server.py` (เปิดบริการ `/test/echo`) และเทอร์มินัลที่ 2 รัน `03-client.py` เพื่อส่งข้อความไปหาเซิร์ฟเวอร์และรับคำตอบกลับ  
3. ทดสอบคำสั่งตรวจสอบ `robotos service list` และ `robotos service info /test/echo`  
* **ผลลัพธ์ที่ต้องได้:** ฝั่ง Client แสดงผล `reply: 'hello robotos' (seq 1)` ฝั่ง Server แสดงข้อความที่ได้รับ และ `service info` ระบุว่า `echo_server` เป็นผู้ให้บริการ

### **ขั้นตอนที่ 4: ทดสอบงานระยะยาวและการสั่งยกเลิกด้วย Action (Workshop 04\)**

1. เทอร์มินัลที่ 1 รัน `04-cycle_server.py` (จำลองรอบเครื่องจักร 5 ขั้นตอน ขั้นตอนละ 1 วินาที บน `/machine/01/cycle`) และเทอร์มินัลที่ 2 รัน `04-cycle_client.py`  
2. สังเกตการทำงานจนครบ 5 ขั้นตอน จากนั้นทดลองแก้ไขโค้ด `04-cycle_client.py` ให้เรียก `cli.cancel(goal_id)` ทันทีที่ได้รับ `feedback` ครั้งแรก แล้วรันใหม่อีกครั้ง  
* **ผลลัพธ์ที่ต้องได้:** รอบแรกได้ข้อความคืบหน้า `step 1/5` ถึง `step 5/5` และจบด้วย `result: SUCCEEDED — 'cycle complete'` ส่วนรอบที่เพิ่มคำสั่งยกเลิกจะได้สถานะ `CANCELED` พร้อมข้อความตอบกลับ `'aborted'` จากเซิร์ฟเวอร์

### **ขั้นตอนที่ 5: ปรับค่า Parameter สดขณะโหนดกำลังรัน (Workshop 05\)**

1. เทอร์มินัลที่ 1 รัน `05-tuning_node.py` ซึ่งพิมพ์ค่า `setpoint=42` และ `mode=auto` ทุกๆ 2 วินาที  
2. เทอร์มินัลที่ 2 รันคำสั่ง `robotos param list tuning_node`, เปลี่ยนค่าสดด้วย `robotos param set tuning_node setpoint 77`, ทดสอบบันทึกค่าลงไฟล์ด้วย `robotos param save tuning_node tune.toml` และโหลดกลับด้วย `robotos param load tuning_node tune.toml`  
3. ทดสอบคำสั่ง `robotos lifecycle get tuning_node` และ `robotos lifecycle set tuning_node inactive` เพื่อสังเกตพฤติกรรมของโหนด Python  
* **ผลลัพธ์ที่ต้องได้:** เทอร์มินัลที่ 1 เปลี่ยนค่าที่พิมพ์เป็น `setpoint=77` ทันทีโดยไม่ต้องปิดเปิดโหนดใหม่ ไฟล์ `tune.toml` ถูกสร้างและโหลดกลับได้ ส่วนคำสั่ง `lifecycle get` แสดงสถานะ `active` และ `lifecycle set` แจ้งปฏิเสธว่า `node is unmanaged (auto-active)` ตามการออกแบบของ Python SDK รุ่นนี้

### **ขั้นตอนที่ 6: บันทึกและเล่นซ้ำข้อมูลด้วย `.rbag` (Workshop 06\)**

1. รัน `02-sim_sensor.py` ทิ้งไว้ในเทอร์มินัลที่ 1 แล้วใช้เทอร์มินัลที่ 2 สั่งบันทึกข้อมูลเป็นเวลา 10 วินาทีด้วยคำสั่ง `robotos record /machine/01/sensor/imu -o machine_run.rbag --duration-s 10`  
2. ตรวจสอบรายละเอียดไฟล์ด้วย `robotos bag info machine_run.rbag` จากนั้น **หยุดรัน `02-sim_sensor.py`**  
3. เปิดรัน `02-monitor.py` รอไว้ประมาณ 2–3 วินาทีเพื่อให้ระบบจับคู่เซสชันทัน แล้วสั่งเล่นข้อมูลซ้ำด้วย `robotos play machine_run.rbag` (สามารถทดลอง `--rate 2.0` หรือ `--dry-run`)  
* **ผลลัพธ์ที่ต้องได้:** `bag info` แสดงจำนวนข้อความประมาณ 100 ข้อความ ($10\text{\ Hz}\times 10\text{\ s}$) และ `02-monitor.py` ได้รับข้อมูลที่เล่นซ้ำเสมือนมีเซนเซอร์ส่งข้อมูลสดอยู่จริง

### **ขั้นตอนที่ 7: สร้าง Mini Digital Twin แบบวงปิด (Workshop 07 — Capstone)**

1. เทอร์มินัลที่ 1 รันเครื่องจักรจำลอง `07-machine.py` (ส่งสถานะความเร็วความถี่ 5 Hz ลง `/machine/01/state` และรอรับคำสั่งจาก `/machine/01/cmd`)  
2. เทอร์มินัลที่ 2 รันฝาแฝดดิจิทัล `07-twin.py` และเทอร์มินัลที่ 3 เปิดหน้าต่าง `robotos ui` เพื่อดูกราฟการเชื่อมต่อสองทิศทาง  
3. ทดสอบบันทึกการทำงานของเครื่องจักรลงไฟล์ `shift.rbag` แล้วนำมาเล่นซ้ำให้ Twin รับชมเพื่อพิสูจน์แนวคิด Virtual Commissioning  
* **ผลลัพธ์ที่ต้องได้:** ในช่วง 5 วินาทีแรก Twin แสดงความเร็ว `speed=0.00` เมื่อ Twin ส่งคำสั่ง `START` ความเร็วจะไต่ระดับขึ้นไปจนอิ่มตัวที่ `speed=1.00` และเมื่อส่งคำสั่ง `STOP` ความเร็วจะลดระดับกลับลงมาเป็น `speed=0.00` โดยคุยผ่าน Topic ล้วนๆ

---

## **8\. ตัวอย่างโค้ดและการตั้งค่า**

### **8.1 การติดตั้งครั้งแรกและการตั้งค่าทุกครั้งที่เปิดเทอร์มินัลใหม่**

บน **Windows (PowerShell เท่านั้น)**:

```
cd code
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install .\robotos-0.3.0-py3-none-win_amd64.whl protobuf
$env:PATH = "$PWD\robotos-v0.3.0-windows-x64\bin;$env:PATH"
python -c "import robotos; print(robotos.Node.version())"
robotos version
```

บน **macOS / Linux**:

```sh
cd code
python3 -m venv .venv && source .venv/bin/activate
pip install ./robotos-0.3.0-py3-none-any.whl protobuf
export PATH="$PWD/robotos-v0.3.0-macos-arm64/bin:$PATH"   # หรือเปลี่ยนเป็น robotos-v0.3.0-linux-x64/bin บน Linux
python3 -c "import robotos; print(robotos.Node.version())"
robotos version
```

สำหรับ **การเปิดหน้าต่างเทอร์มินัลใหม่ในครั้งถัดไป** (รันจากโฟลเดอร์ `code/`):

```
# Windows PowerShell
. .\env.ps1
```

```sh
# macOS / Linux
source ./env.sh
```

ไฟล์ตั้งค่า IDE `pyrightconfig.json` ในโฟลเดอร์ `code/`:

```json
{
  "venvPath": ".",
  "venv": ".venv",
  "pythonVersion": "3.10",
  "stubPath": "typings",
  "include": ["."],
  "exclude": [".venv", "robotos-v*/**", "typings"]
}
```

### **8.2 ตัวอย่างโค้ด Mini Digital Twin (Workshop 07\)**

ไฟล์ที่ 1: โหนดเครื่องจักรจำลอง (`nd3/docs/week03/workshops/code/07-machine.py`)

```py
import time, threading
import robotos
from robotos.messages.robotos.sensor.v1.imu_pb2 import Imu

STATE, CMD = "/machine/01/state", "/machine/01/cmd"
state = {"speed": 0.0, "running": False}
lock = threading.Lock()

with robotos.Node("machine") as node:
    pub = node.create_publisher(STATE, Imu)

    def on_cmd(msg, meta):
        with lock:
            if "START" in msg.frame_id:
                state["running"] = True
            elif "STOP" in msg.frame_id:
                state["running"] = False
    node.create_subscriber(CMD, Imu).on_message(on_cmd)

    while True:
        with lock:
            if state["running"]:
                state["speed"] = min(1.0, state["speed"] + 0.1)
            else:
                state["speed"] = max(0.0, state["speed"] - 0.2)
            v = state["speed"]
        pub.publish(Imu(timestamp_ns=time.time_ns(),
                        frame_id="machine_01",
                        acceleration={"x": v}))   # speed -> acc.x
        time.sleep(0.2)
```

ไฟล์ที่ 2: โหนดฝาแฝดดิจิทัล (`nd3/docs/week03/workshops/code/07-twin.py`)

```py
import time
import robotos
from robotos.messages.robotos.sensor.v1.imu_pb2 import Imu

STATE, CMD = "/machine/01/state", "/machine/01/cmd"
mirror = {"speed": None, "stamp": None}

def watch(seconds):             # print the mirror once a second
    for _ in range(seconds):
        if mirror["speed"] is not None:
            print(f"  twin sees speed={mirror['speed']:.2f}")
        time.sleep(1)

with robotos.Node("twin") as node:
    def on_state(msg, meta):
        mirror["speed"] = msg.acceleration.x
        mirror["stamp"] = msg.timestamp_ns
    node.create_subscriber(STATE, Imu).on_message(on_state)
    cmd = node.create_publisher(CMD, Imu)

    watch(5)                      # idle — speed sits at 0.0

    print("twin sends START")
    cmd.publish(Imu(frame_id="START"))
    watch(8)                      # speed ramps 0.1 -> 1.0

    print("twin sends STOP")
    cmd.publish(Imu(frame_id="STOP"))
    watch(6)                      # speed decays back to 0.0
```

* **คำอธิบายเสริม:** ใน `07-machine.py` มีการใช้ `threading.Lock()` ป้องกันตัวแปร `state` เนื่องจากฟังก์ชันรับคำสั่ง `on_cmd` ถูกเรียกทำงานแบบ Event-driven บนเธรดเบื้องหลัง ในขณะที่ลูปหลัก `while True` กำลังอ่านและปรับค่าความเร็วทุกๆ 200 มิลลิวินาที (5 Hz)

---

## **9\. ภาพหรือแผนภาพประกอบ**

### **9.1 ภาพประกอบที่มีอยู่ใน Repository (อ้างอิงด้วย Relative Path จาก `nd3/docs/`)**

(week03/assets/robotos-map.png) แผนผังภาพรวมการเชื่อมต่อของ robotos

(week03/assets/robotos.png) สรุปสถาปัตยกรรมและคำศัพท์สำคัญของ robotos ในภาพเดียว

| บทเรียน / ส่วนเนื้อหา | Relative Path ของไฟล์ภาพ (เทียบจาก `nd3/docs/`) | คำอธิบายเนื้อหาในภาพ |
| ----- | ----- | ----- |
| Week 03 Map | `week03/assets/robotos-map.png` | แผนที่ความสัมพันธ์ของโหนดและเครื่องมือใน `robotos` |
| Week 03 Overview | `week03/assets/robotos.png` | โปสเตอร์สรุปนิยาม กราฟ Runtime/Transport รูปแบบการสื่อสาร และการเชื่อมบอร์ด |
| Week 02 บทที่ 01 | `week02/lessons/images/01-why-ros-and-digital-twin.png` | การเปลี่ยนผ่านจากระบบ Automation เดิมสู่ยุค ROS และ Digital Twin |
| Week 02 บทที่ 02 | `week02/lessons/images/02-the-graph.png` | โครงสร้างกราฟ โหนด และท็อปปิก เทียบกับ Scan Cycle |
| Week 02 บทที่ 03 | `week02/lessons/images/03-messages-and-schema.png` | สัญญาข้อมูล Message และ Schema เทียบกับ Tag Table |
| Week 02 บทที่ 04 | `week02/lessons/images/04-services-and-actions.png` | เปรียบเทียบการสั่งงานแบบ Service และ Action |
| Week 02 บทที่ 05 | `week02/lessons/images/05-parameters-and-lifecycle.png` | การจัดการค่า Parameter และสถานะ Lifecycle ของโหนด |
| Week 02 บทที่ 06 | `week02/lessons/images/06-tf-frames.png` | ระบบพิกัดอ้างอิง TF และโครงสร้างต้นไม้ Frame Tree |
| Week 02 บทที่ 07 | `week02/lessons/images/07-observe-and-debug.png` | เครื่องมือเฝ้าสังเกตและดีบักระบบกระจายศูนย์ |
| Week 02 บทที่ 08 | `week02/lessons/images/08-qos-and-determinism.png` | คุณภาพการบริการ QoS และการแยกชั้นเวลาจริง |
| Week 02 บทที่ 09 | `week02/lessons/images/09-digital-twin.png` | นิยามและองค์ประกอบของระบบ Digital Twin ที่มีชีวิต |
| Week 02 บทที่ 10 | `week02/lessons/images/10-twin-meets-middleware.png` | การบูรณาการ Digital Twin เข้ากับ Middleware และสะพานเชื่อมบอร์ดจริง |
| Week 02 บทที่ 11 | `week02/lessons/images/11-three-languages.png` | การเชื่อมต่อโหนดข้ามภาษา C, Rust และ Python บนกราฟเดียวกัน |

### **9.2 แผนภาพ Mermaid เสริม**

**แผนภาพที่ 1: เส้นทางการเรียนรู้และสถาปัตยกรรมระบบบนคอมพิวเตอร์เครื่องเดียว (Week 01–03 สู่การต่อยอดบอร์ดจริง)**

```
flowchart LR
    subgraph W1_W2["Week 01–02: ปรับกรอบความคิด"]
        A["PLC / Scan Cycle เดิม"] --> B["ROS Thinking (11 บทเรียน)"]
        B --> C["แนวคิด Digital Twin"]
    end
    subgraph W3["Week 03: ปฏิบัติการบน Laptop (Zenoh Local Transport)"]
        D["Python Nodes (02–07)"] <--> G(("robotos Graph"))
        E["robotos CLI & Recorder (.rbag)"] <--> G
        F["Inspector UI (127.0.0.1:4789)"] <--> G
    end
    subgraph NEXT["สัปดาห์ถัดไป: เชื่อมฮาร์ดแวร์จริง"]
        H["บอร์ด ESP32-S3"] -->|"USB / BLE / Wi-Fi"| I["Host Bridge"]
        I <--> G
    end
    C --> W3
```

**แผนภาพที่ 2: ลำดับการสื่อสารแบบวงปิดของ Mini Digital Twin (Workshop 07 Capstone)**

```
sequenceDiagram
    participant M as โหนดเครื่องจักร 07-machine.py
    participant S as ท็อปปิก /machine/01/state
    participant T as โหนดฝาแฝด 07-twin.py
    participant C as ท็อปปิก /machine/01/cmd
    participant R as เครื่องมือ CLI และไฟล์ .rbag

    M->>S: Publish ความเร็ว 0.00 ทุก 200 ms (5 Hz)
    S->>T: Subscribe อัปเดตค่าในตัวแปร mirror
    S->>R: ดักฟังหรือบันทึกลง shift.rbag ได้พร้อมกัน
    Note over T: รอสังเกตสถานะว่าง 5 วินาที
    T->>C: Publish คำสั่ง START
    C->>M: รับคำสั่ง เปลี่ยนสถานะ running = True
    M->>S: ความเร็วไต่ระดับ +0.1 ต่อรอบ จนถึง 1.00
    S->>T: mirror ซิงก์เห็นความเร็วขึ้นถึง 1.00
    T->>C: Publish คำสั่ง STOP
    C->>M: รับคำสั่ง เปลี่ยนสถานะ running = False
    M->>S: ความเร็วลดระดับ -0.2 ต่อรอบ กลับสู่ 0.00
    S->>T: mirror ซิงก์เห็นความเร็วกลับสู่ 0.00
```

**แผนภาพที่ 3: ผังตัดสินใจเลือกใช้ช่องทางสื่อสารใน `robotos`**

```
flowchart TD
    Q1{"ต้องการส่งข้อมูลหรือสั่งงานแบบใด?"}
    Q1 -->|"ข้อมูลไหลต่อเนื่องทางเดียว เช่น ค่าเซนเซอร์"| R1["ใช้ Topic (Publish / Subscribe)"]
    Q1 -->|"ปรับค่าตั้งต้นของโหนดขณะรัน เช่น setpoint"| R2["ใช้ Parameter (ต้องเปิด set_allow_remote_params)"]
    Q1 -->|"สั่งให้ทำงานและต้องการคำตอบกลับ"| Q2{"งานเสร็จทันทีหรือไม่?"}
    Q2 -->|"เสร็จทันที เช่น รีเซ็ตตัวนับ / อ่านสถานะ"| R3["ใช้ Service (Request / Response)"]
    Q2 -->|"ใช้เวลานาน ต้องดูความคืบหน้าหรือยกเลิกกลางคันได้"| R4["ใช้ Action (Goal / Feedback / Cancel / Result)"]
```

### **9.3 ข้อเสนอแนะภาพประกอบที่ควรจัดทำเพิ่มเติม**

1. ภาพหน้าจอเว็บเบราว์เซอร์ Inspector UI ([http\://127.0.0.1](http://127.0.0.1):4789) ขณะโหนด `machine` และ `twin` เชื่อมหากันผ่าน 2 ท็อปปิกใน Workshop 07  
2. ภาพเปรียบเทียบหน้าต่าง PowerShell 2 หน้าต่างวางคู่กันขณะรัน `05-tuning_node.py` และสั่งเปลี่ยนค่าพารามิเตอร์สดด้วย `robotos param set`  
3. ภาพผลลัพธ์คำสั่ง `robotos bag info machine_run.rbag` เพื่อแสดงโครงสร้างเมทาดาทาของไฟล์บันทึก

---

## **10\. ปัญหาที่พบบ่อยและวิธีตรวจสอบ**

| อาการที่พบ | สาเหตุหลัก | วิธีตรวจสอบและแก้ไข |
| ----- | ----- | ----- |
| `robotos: command not found` หรือ `The term 'robotos' is not recognized` | เปิดหน้าต่างเทอร์มินัลใหม่ทำให้ค่า `PATH` ชั่วคราวหายไป | เข้าไปที่โฟลเดอร์ `code/` แล้วรัน `source ./env.sh` (macOS/Linux) หรือ `. .\env.ps1` (Windows PowerShell) |
| `invalid topic name "C:/Program Files/Git/..."` | เผลอรันคำสั่งในโปรแกรม **Git Bash** บน Windows ซึ่งแปลงเครื่องหมาย `/` หน้าชื่อ Topic เป็นพาธไฟล์ | ปิด Git Bash แล้วเปลี่ยนไปใช้งาน **Windows PowerShell** เท่านั้น |
| `ModuleNotFoundError: robotos` ทั้งที่เปิด `(.venv)` อยู่แล้ว | บน Windows เผลอพิมพ์คำสั่ง `python3` ซึ่งชี้ข้าม `.venv` หรือยังไม่ได้ติดตั้งไฟล์ `.whl` | บน Windows ให้ใช้คำสั่ง **`python`** เสมอ (ส่วน macOS/Linux ใช้ `python3`) และตรวจว่าติดตั้ง `.whl` ตรงรุ่น OS |
| `file does not exist` ตอนสั่ง `pip install` ไฟล์ `.whl` | เทอร์มินัลค้างอยู่ในโฟลเดอร์ย่อย `robotos-v0.3.0-*/` แทนที่จะอยู่ที่โฟลเดอร์ `code/` | พิมพ์ `cd ..` กลับมาที่โฟลเดอร์ `code/` แล้วรันคำสั่ง `pip install` ใหม่ |
| การเปิดใช้งาน `Activate.ps1` บน Windows ถูกบล็อก | นโยบายความปลอดภัยเริ่มต้นของ PowerShell ไม่อนุญาตให้รันสคริปต์ในเครื่อง | รันคำสั่ง `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` เพียงครั้งเดียวใน PowerShell |
| หน้าจอ `robotos ui` เปิดขึ้นแต่ว่างเปล่า | ยังไม่มีโหนดใดรันอยู่ในระบบ (เป็นอาการปกติเมื่อเพิ่งเปิดครั้งแรก) | รันโหนดตัวอย่าง `rust-publisher` หรือสคริปต์ Python โหนดจะปรากฏขึ้นเองอัตโนมัติ |
| สั่ง `robotos param set` แล้วถูกปฏิเสธ (Denied) | โหนดปลายทางไม่ได้เปิดอนุญาตให้แก้ไขค่าจากภายนอก | ตรวจสอบว่าในโค้ดของโหนดมีการเรียก `node.set_allow_remote_params(True)` แล้ว |
| สั่ง `robotos lifecycle set` แล้วขึ้น `node is unmanaged (auto-active)` | โหนดที่สร้างด้วย Python SDK รุ่น `0.3.0` ทำงานแบบ Active อัตโนมัติเสมอ | ไม่ใช่ข้อผิดพลาดของเครื่องผู้เรียน ฟีเจอร์เปลี่ยนสถานะ Lifecycle รองรับเฉพาะโหนดฝั่ง Rust SDK และ Embedded |
| สั่ง `robotos play` แล้วขึ้นเตือน `no subscribers matched` | สั่งเล่นไฟล์ `.rbag` เร็วเกินไปก่อนที่โหนดผู้รับจะประกาศตัวตนเสร็จ | เปิดรัน `02-monitor.py` ทิ้งไว้ก่อนประมาณ 2–3 วินาทีแล้วค่อยสั่ง `robotos play` |

---

## **11\. ข้อควรระวัง**

1. **ห้ามใช้ Git Bash บนระบบ Windows โดยเด็ดขาด:** ทั้งการใช้งาน `robotos` ในสัปดาห์ที่ 3 และการใช้งานเครื่องมือ `ESP-IDF` (`idf.py`) สำหรับบอร์ดจริงในสัปดาห์ถัดไป จะเกิดปัญหาพาธเพี้ยนและตัวแปรสภาพแวดล้อม `MSYSTEM` ขัดข้อง ต้องใช้ **PowerShell** เท่านั้น  
2. **แยกแยะไฟล์ติดตั้ง 2 ส่วนออกจากกันเสมอ:** โฟลเดอร์ `robotos-v0.3.0-*/` คือตัวโปรแกรม CLI สำหรับเรียกคำสั่ง `robotos` บนเทอร์มินัล ส่วนไฟล์ `robotos-0.3.0-*.whl` คือไลบรารีสำหรับภาษา Python ต้องตั้งค่าทั้งคู่ให้ครบและเลือกไฟล์ `.whl` ให้ตรงกับระบบปฏิบัติการของตนเองเท่านั้น  
3. **ความปลอดภัยของการเปิดรับคำสั่งระยะไกล:** ค่าเริ่มต้นของ `robotos` ปิดกั้นการเขียนค่าพารามิเตอร์จากภายนอกเพื่อความปลอดภัย การเปิด `set_allow_remote_params(True)` จึงต้องทำเฉพาะโหนดที่ตั้งใจให้ปรับจูนได้  
4. **ความเข้าใจเรื่องเวลาเมื่อเล่นซ้ำไฟล์ `.rbag`:** การสั่ง `robotos play` จะรักษาระยะห่างเวลาสัมพัทธ์ระหว่างข้อความและคงค่าเวลาเดิมที่ฝังอยู่ในข้อมูล (`Imu.timestamp_ns`) ไว้ แต่เวลาที่ข้อความวิ่งถึงปลายทางระดับเครือข่ายจะเป็นเวลาปัจจุบันขณะเล่นซ้ำ  
5. **ข้อควรระวังเรื่องแกนพิกัดเมื่อเชื่อมต่อกับซิมูเลเตอร์สามมิติ:** ตามเอกสาร `coordinate-frames.md` ซิมูเลเตอร์คลังสินค้าแยกส่วนใช้ระบบพิกัดแกน **Y ชี้ขึ้น (พื้น XZ)** ในขณะที่ข้อความมาตรฐานบน Topic ยังคงใช้พิกัดแบบ ROS คือ **แกน Z ชี้ขึ้น (พื้น XY)** โดยแปลงค่าตามความสัมพันธ์ `odom.x = sim.x` และ `odom.y = -sim.z`  
6. **Digital Twin ไม่ใช่ระบบความปลอดภัยแทนฮาร์ดแวร์:** ข้อมูลบนมิดเดิลแวร์มีความหน่วง (Lag/Jitter) เสมอ ระบบหยุดฉุกเฉินและ Safety Interlock ของจริงต้องทำงานอยู่บนฮาร์ดแวร์ของเครื่องจักรจริงเท่านั้น

---

## **12\. สรุป**

เนื้อหาช่วง `week01–week03` ของสายการเรียนรู้ **ND03 — Automation & Robotics** วางรากฐานสำคัญให้ผู้เริ่มต้นก้าวข้ามจากโลกการเขียนโปรแกรมควบคุมแบบรวมศูนย์ (Scan Cycle / PLC) ไปสู่สถาปัตยกรรมซอฟต์แวร์แบบกระจายศูนย์ด้วย `robotos` ผู้เรียนได้ทำความเข้าใจภาษากลางของระบบหุ่นยนต์ยุคใหม่ผ่านโครงสร้างกราฟ โหนด การรับ-ส่งข้อมูลตามสัญญา Schema (Topic, Service, Action, Parameter) การตรวจแก้ปัญหาด้วยการบันทึกและเล่นซ้ำไฟล์ `.rbag` ไปจนถึงการประกอบร่างทั้งหมดขึ้นเป็น **Mini Digital Twin แบบวงปิด** บนคอมพิวเตอร์ของตนเอง เพื่อเตรียมพร้อมรับข้อมูลจริงจากบอร์ดไมโครคอนโทรลเลอร์ ESP32-S3 และต่อยอดสู่ระบบ AI ในสัปดาห์ถัดไป

---

## **13\. แหล่งข้อมูลและอ่านเพิ่มเติม**

### **รายการไฟล์ต้นฉบับใน Repository สำหรับตรวจสอบย้อนกลับ**

* หน้าหลักของโครงการ KMUTT ND69 (`README.md`): [GitHub \- drsanti/kmutt-nd69 · GitHub](https://github.com/drsanti/kmutt-nd69)  
* โครงสร้างโฟลเดอร์เอกสารสาย ND03 (`nd3/docs`): [api.github.com](https://api.github.com/repos/drsanti/kmutt-nd69/contents/nd3/docs)  
* สารบัญหลักสาย ND03 (`nd3/docs/README.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/README.md)  
* ตารางกำหนดการเรียนสาย ND03 (`Schedule/ND3.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/Schedule/ND3.md)  
* เอกสารเปิดตัว Week 01 (`nd3/docs/week01/README.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week01/README.md)  
* สารบัญบทเรียนทฤษฎี Week 02 (`nd3/docs/week02/README.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week02/README.md)  
* บทเรียน Week 02 บทที่ 01 (`01-why-ros-and-digital-twin.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week02/lessons/01-why-ros-and-digital-twin.md)  
* บทเรียน Week 02 บทที่ 02 (`02-the-graph.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week02/lessons/02-the-graph.md)  
* บทเรียน Week 02 บทที่ 03 (`03-messages-and-schema.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week02/lessons/03-messages-and-schema.md)  
* บทเรียน Week 02 บทที่ 04 (`04-services-and-actions.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week02/lessons/04-services-and-actions.md)  
* บทเรียน Week 02 บทที่ 05 (`05-parameters-and-lifecycle.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week02/lessons/05-parameters-and-lifecycle.md)  
* บทเรียน Week 02 บทที่ 06 (`06-tf-frames.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week02/lessons/06-tf-frames.md)  
* บทเรียน Week 02 บทที่ 09 (`09-digital-twin.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week02/lessons/09-digital-twin.md)  
* บทเรียน Week 02 บทที่ 10 (`10-twin-meets-middleware.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week02/lessons/10-twin-meets-middleware.md)  
* บทเรียน Week 02 บทที่ 11 (`11-three-languages.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week02/lessons/11-three-languages.md)  
* ภาพรวมเนื้อหา Week 03 (`nd3/docs/week03/README.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week03/README.md)  
* แผนที่ภาพรวมสถาปัตยกรรม (`nd3/docs/week03/SYSTEM-OVERVIEW.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week03/SYSTEM-OVERVIEW.md)  
* สารบัญปฏิบัติการทั้ง 7 เวิร์กชอป (`nd3/docs/week03/workshops/README.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week03/workshops/README.md)  
* เวิร์กชอปที่ 01 (`01-getting-started.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week03/workshops/01-getting-started.md)  
* เวิร์กชอปที่ 02 (`02-pub-sub.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week03/workshops/02-pub-sub.md)  
* เวิร์กชอปที่ 06 (`06-record-replay.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week03/workshops/06-record-replay.md)  
* เวิร์กชอปที่ 07 (`07-mini-digital-twin.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week03/workshops/07-mini-digital-twin.md)  
* คู่มือการตั้งค่าสภาพแวดล้อมโค้ด (`SETUP.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week03/workshops/code/SETUP.md)  
* เอกสารอ้างอิงระบบพิกัด (`coordinate-frames.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd3/docs/week03/workshops/code/coordinate-frames.md)  
* รายการซอร์สโค้ดและแพ็กเกจในโฟลเดอร์ `code/` (`nd3/docs/week03/workshops/code`): [api.github.com](https://api.github.com/repos/drsanti/kmutt-nd69/contents/nd3/docs/week03/workshops/code)

### **Checklist เตรียมความพร้อมก่อนเริ่มทดลองจริง**

* \[ \] ดาวน์โหลดหรือ Clone โครงการลงเครื่องคอมพิวเตอร์ และตรวจสอบว่ามีโฟลเดอร์ `nd3/docs/week03/workshops/code/` ครบถ้วน  
* \[ \] ตรวจสอบว่าติดตั้ง Python เวอร์ชัน 3.10 ขึ้นไปแล้ว  
* \[ \] หากใช้ระบบ Windows เปิดโปรแกรม **PowerShell** เตรียมไว้เรียบร้อย (ไม่ได้เปิด Git Bash) และจำไว้เสมอว่าต้องพิมพ์คำสั่ง `python` ไม่ใช่ `python3`  
* \[ \] อ่านทำความเข้าใจแผนผังใน `SYSTEM-OVERVIEW.md` จนแยกแยะหน้าที่ของ Topic, Service, Action และ Parameter ได้ชัดเจน  
* \[ \] สร้าง `.venv` ในโฟลเดอร์ `code/` ติดตั้งไฟล์ `.whl` ที่ตรงกับระบบปฏิบัติการคู่กับ `protobuf` เรียบร้อยแล้ว  
* \[ \] ทดสอบรัน `source ./env.sh` หรือ `. .\env.ps1` แล้วคำสั่ง `robotos version` และ `robotos doctor` ทำงานผ่านทั้งหมด พร้อมเริ่มรัน Workshop 01–07 ตามลำดับ

