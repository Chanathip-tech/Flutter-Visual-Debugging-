# Flutter Visual Debugging Report (Chapter 3)

**Course:** 09131306 Mobile Application Program Development  
**Student ID:** `<YOUR_STUDENT_ID>`  
**Repository:** `<YOUR_PUBLIC_GITHUB_URL>`

---

## Challenge 1: Student Profile (`lib/screens/challenge_1_profile.dart`)

### Visual Defects Found (Before)
- พื้นหลังหน้าจอเป็นสีเหลืองสว่าง (`Colors.yellow.shade100`) ทำให้ดูไม่สมดุลและรบกวนสายตา
- `AppBar` ใช้สี `Colors.deepPurple` และ `centerTitle: false` ทำให้หัวข้อไม่กึ่งกลาง
- `Padding` รอบนอกแคบเกินไป (`EdgeInsets.all(4)`) และจัดแนวเป็น `CrossAxisAlignment.end`
- `CircleAvatar` มีขนาดเล็ก (`radius: 19`) และใช้สีแดงไม่เข้ากับธีม
- ขนาดและสีตัวอักษรผิดสัดส่วน (ชื่อ 12px สีแดง, รหัสนักศึกษา 28px สีน้ำเงิน, สาขา 10px)
- ส่วน `About Me` ใช้พื้นหลังสีส้มและ `padding: 2` แยกออกจากเนื้อหา
- ปุ่ม `View Profile` ใช้สีชมพูตัดกับตัวอักษรสีเหลือง ทำให้อ่านยาก

### Corrections Made (After)
- เปลี่ยนพื้นหลัง `Scaffold` เป็น `Colors.grey.shade50` และคุมธีม `AppBar` ด้วย `Colors.indigo` ตัวอักษรสีขาว พร้อม `centerTitle: true`
- เพิ่ม `Padding` รอบนอกเป็น `EdgeInsets.all(20)` และจัดองค์ประกอบหลักให้อยู่กึ่งกลาง/ชิดซ้ายอย่างเหมาะสม
- ขยาย `CircleAvatar` เป็น `radius: 40` โทนสี `Colors.indigo.shade100` และไอคอนสี `Colors.indigo`
- ปรับ `TextStyle` เป็น: ชื่อ 21px bold, รหัสนักศึกษา 14px สีเทา, สาขา 15px สี `Colors.indigo.shade700`
- รวมหัวข้อ `About Me` และคำอธิบายไว้ใน `Container` มุมมน (`borderRadius: 12`) พื้นหลังสีอ่อน และ `padding: EdgeInsets.all(16)`
- ปรับปุ่ม `ElevatedButton` เป็นพื้นหลัง `Colors.indigo` ตัวอักษรสีขาว ขอบมนและเต็มความกว้าง

### Screenshots
| Before | After |
| :---: | :---: |
| `screenshots/challenge_1_before.png` | `screenshots/challenge_1_after.png` |

---

## Challenge 2: Course Cards (`lib/screens/challenge_2_courses.dart`)

### Visual Defects Found (Before)
- หัวข้อ `Enrolled Courses` จัดชิดขวา ขนาดเล็ก (12px) และใช้สีแดง
- `Padding` รอบนอกแคบ (`EdgeInsets.all(3)`) และระยะห่างระหว่างวิชาไม่เท่ากัน (`SizedBox(width: 50)` กับ `width: 8`)
- รายการวิชาทั้ง 3 วิชาไม่มีกรอบการ์ด (`Container`) เป็นเพียงไอคอนและข้อความลอย ๆ
- ไอคอนของวิชา `Data Science (CS202)` เป็นสีแดง ไม่ตรงกับอีก 2 วิชาที่ใช้ `Colors.indigo`
- ข้อความ `Total Courses: 3` เป็นสีชมพู และปุ่ม `View All Courses` ใช้พื้นหลังสีมะนาวตัดตัวอักษรสีขาว ทำให้อ่านยาก

### Corrections Made (After)
- ปรับหัวข้อ `Enrolled Courses` ชิดซ้าย ขนาด 22px bold พร้อม `Padding` รอบนอก 20px และเว้นระยะหลังหัวข้อ 22px
- สร้าง `_buildCourseCard` ห่อทั้ง 3 รายการด้วย `Container` ที่มีพื้นหลัง `Colors.indigo.shade50`, `borderRadius: 12`, ขอบ และ padding สม่ำเสมอกัน
- ใช้ `Expanded` และ `SizedBox(width: 12)` แบ่งความกว้างทั้ง 3 การ์ดให้เท่ากันและป้องกัน overflow
- แก้สีไอคอน `Data Science (CS202)` จาก `Colors.red` เป็น `Colors.indigo` ให้ตรงกันทุกการ์ด (ขนาด 28px)
- ปรับสีข้อความ `Total Courses: 3` และปุ่ม `View All Courses` ให้เป็นโทนสี `Colors.indigo` อ่านง่ายชัดเจน

### Screenshots
| Before | After |
| :---: | :---: |
| `screenshots/challenge_2_before.png` | `screenshots/challenge_2_after.png` |

---

## Challenge 3: Weekly Schedule (`lib/screens/challenge_3_schedule.dart`)

### Visual Defects Found (Before)
- หัวข้อ `Monday` ชิดขวา ขนาด 12px สีแดง และ `Padding` รอบนอกแคบ (`EdgeInsets.all(5)`)
- การ์ดตารางเรียน 2 รายการใช้สีไม่เข้ากัน (`Colors.yellow` และ `Colors.pink.shade100`) และไม่มีมุมมน
- ไอคอนนาฬิกา (`Icons.schedule`) ใช้สีไม่ตรงกัน (สีแดง กับ สีเขียว)
- ชื่อวิชายาวใน `Row` ไม่มีตัวจัดการความกว้าง ทำให้เสี่ยงเกิด `RenderFlex overflow` บนหน้าจอมือถือ (~390px)
- ข้อความ `No classes on Tuesday` ใช้สีม่วงและขนาดเล็ก (11px)

### Corrections Made (After)
- ปรับหัวข้อ `Monday` ชิดซ้าย ขนาด 22px bold, `Padding` รอบนอก 20px และเว้นระยะแนวตั้ง 16–20px
- จัด `AppBar` ให้ `centerTitle: true`
- สร้าง `_buildScheduleCard` ให้ทั้ง 2 รายการเป็นการ์ดมุมมน (`borderRadius: 12`) พื้นหลัง `Colors.indigo.shade50` และ `padding: 14` เหมือนกัน
- ปรับไอคอน `Icons.schedule` ให้มีขนาด 20px และสี `Colors.indigo` เท่ากันทั้ง 2 รายการ
- ครอบชื่อวิชาด้วย `Expanded` พร้อม `maxLines: 1` และ `TextOverflow.ellipsis` เพื่อป้องกันข้อความล้นบนจอแคบ
- ปรับสไตล์ข้อความ `No classes on Tuesday` ให้อยู่ในกล่องสีเทาอ่อน ขนาด 13px อ่านง่าย

### Screenshots
| Before | After |
| :---: | :---: |
| `screenshots/challenge_3_before.png` | `screenshots/challenge_3_after.png` |

---

## Challenge 4: University Dashboard (`lib/screens/challenge_4_dashboard.dart`)

### Visual Defects Found (Before)
- พื้นหลังหน้าจอเป็นสีเขียว (`Colors.green.shade100`) และ `AppBar` ไม่จัดกึ่งกลาง (`centerTitle: false`)
- ข้อความ `Welcome, Student!` และ `Choose a service` จัดชิดขวา ขนาดเล็ก และใช้สีชมพู/แดง
- ไอคอนบริการทั้ง 4 (`Courses`, `Schedule`, `Tasks`, `Notices`) ไม่มีกรอบการ์ด และไอคอน `Tasks` ใช้สีแดงไม่ตรงกับรายการอื่น
- กล่องประกาศ (`Today: 2 upcoming classes`) ใช้พื้นหลัง `Colors.deepOrange` ตัดกับตัวอักษรสีม่วง
- ปุ่ม `Explore` (เหลือง/ขาว) และ `Profile` (แดง/เหลือง) มี contrast ต่ำและสไตล์ไม่เข้ากัน

### Corrections Made (After)
- เปลี่ยนพื้นหลัง `Scaffold` เป็น `Colors.blue.shade50` และตั้ง `AppBar(centerTitle: true)`
- ปรับหัวข้อ `Welcome, Student!` เป็น 22px bold และ `Choose a service` เป็น 15px สีเทา พร้อม `Padding` รอบนอก 20px
- สร้าง `_buildServiceCard` ห่อบริการทั้ง 4 รายการด้วย `Container` สีขาว มุมมน (`borderRadius: 12`) จัดวางเป็นกริด 2x2 ด้วย `Row` และ `Expanded`
- แก้สีไอคอน `Tasks` จาก `Colors.red` เป็น `Colors.indigo` และปรับขนาดไอคอนทั้งหมดเป็น 30px พร้อม label ขนาด 13px
- ปรับกล่องประกาศเป็นพื้นหลังสีขาวขอบมน ตัวอักษรสี `Colors.indigo.shade900`
- ปรับปุ่ม `Explore` (`ElevatedButton` สี `Colors.indigo`) และ `Profile` (`OutlinedButton` ขอบ `Colors.indigo`) ให้มี contrast ชัดและขนาดสมดุล

### Screenshots
| Before | After |
| :---: | :---: |
| `screenshots/challenge_4_before.png` | `screenshots/challenge_4_after.png` |

---

## AI Usage Disclosure

- **AI Tool Used:** Gemini
- **Purpose:** ใช้ช่วยตรวจสอบข้อผิดพลาดด้าน UI/Layout ในโค้ดทั้ง 4 หน้าตามเกณฑ์ของบทเรียน, แนะนำการใช้ Widget และ Property ที่เหมาะสม (เช่น `Expanded`, `BoxDecoration`, `TextOverflow.ellipsis`, `Padding`, `SizedBox`) และช่วยร่างโครงสร้างรายงานสรุป Before/After โดยผู้จัดทำได้นำไปทดสอบรันจริงบน Chrome, แคปภาพหน้าจอตรวจสอบผลลัพธ์ และทำความเข้าใจการแก้ไขในแต่ละจุดด้วยตนเอง
```[cite: 1, 2, 3, 4, 5, 6]