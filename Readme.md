# Service all

- gitlab
- jenkins
- postgres
- sonarqube

## step setup default

### สร้าง folder สำหรับ bind ค่า volumn ลงมายังเครื่องเรา

หากต้องการเปลี่ยน folder ไว้ให้เปลี่ยน D:/docker-storage เป็นตามที่ต้องการ และแก้ volumes service gitlab ให้เหมือนกัน

- $mkdir D:/docker-storage/gitlab/config
- $mkdir D:/docker-storage/gitlab/data
- $mkdir D:/docker-storage/gitlab/logs

### กำหนดสิทธิ์เข้าถึง folder ของ docker desktop

- เปิด docker desktop
- เลือก ตั้งค่า
- เลือกเมนู "Resources" -> "File sharing"
- เพิ่ม folder "D:\docker-storage" \*\*หากเปลี่ยนข้อที่แล้วให้เป็นชื่อเดียวกัน

### กำหนด mapping Localhost หรือ 127.0.0.1 เป็น gitlab.local

- เปิด Explorer
- วาง path "C:\Windows\System32\drivers\etc\hosts"
- ระบบจะให้เราเลือก program เปิดเพื่อแก้ไข -> เลือกตามต้องการ
- เพิ่ม "127.0.0.1 gitlab.local" บรรทัดใหม่

### run containner by docker-compose

- $docker-compose up -d

เมื่อ started ให้รอ 3-5 นาที เนื่องจากแต่ละ container จะมีติดตั้งโปรแกรมเพิ่มเติมภายใน

---

---

### ตั้งค่า gitlab

http://gitlab.local:9000

\*\*เป็นเพียงการตั้งค่าเบื้องต้นเท่านั้น หากขึ้นเป็น Production ในองค์กรต้องมีการตั้งค่าเรื่องความปลอดภัยที่เพียงพอ

#### ตั้งค่า password สำหรับ gitlab

เมื่อ start docker ได้แล้วจะยังไม่มี username password จะต้องตั้งค่า user สำหรับเข้าใช้งานผ่าน terminal ใน container gitlab
default
user: root
password: P@ssw0rd (ตาม environment GITLAB_ROOT_PASSWORD หรือไม่ได้กำหนดเช็คจาก container gitlab)

check password default หากไม่ได้กำหนด environment GITLAB_ROOT_PASSWORD

- $docker exec -t gitlab grep "Password:" /etc/gitlab/initial_root_password

ทำการ Login ด้วย password ที่แสดงใน terminal

- ไปที่ Edit profile (เลือกที่ Icon profile)
- เลือกเมนู password
- ทำการเปลี่ยน Password ตามต้องการ และบันทึก

หมายเหตุ:

- หากตั้งค่ารหัสผ่าน root ใหม่แล้วเข้าไม่ได้ ให้ทำการ ลบข้อมูลใน D:/docker-storage/gitlab/data โดยทำตามขั้นตอน
- หากต้องการดูการตั้งค่า enviroment เพิ่มเติมดูได้ที่ https://docs.gitlab.com/administration/environment_variables/ (อาจมีการเปลี่ยนแปลงในอนาคต)

- $docker-compose down
- ลบข้อมูลใน folder "D:/docker-storage/gitlab/data"
- $docker-compose up -d

---

---

### ตั้งค่า jenkins

http://localhost:9010

#### แบบที่ 1 ไม่กำหนดข้าม setup ใน environment

##### เข้าใช้งานโดยรหัส default

- เข้า http://localhost:9010/
- Administrator password ให้ใช้ command บรรทัดถัดไป
- $docker exec -t jenkins cat /var/jenkins_home/secrets/initialAdminPassword
- ได้รับ password -> นำมากรอกในช่อง "Administrator password"

##### Customize Jenkins

มีให้เลือก 2 ตัวเลือก suggested plugin และ select plugin

- ในที่นี้จะเลือก "suggested plugin"
- เมื่อเลือกแล้วให้รอ process "Getting Started"

##### Create First Admin User

กำหนดค่าเริ่มต้น (การตั้งค่า ณ ปัจจุบัน)

- username
- password
- confirm password
- full name
- e-mail address

##### Instance Configuration

กำหนด Jenkins URL: สำหรับ root url (default ตาม uri ที่ใช้งาน "http://localhost:9010/")

#### แบบที่ 2 กำหนด environment ข้าม setup ใน environment

    environment:
      - JAVA_OPTS=-Djenkins.install.runSetupWizard=false

เนื่องจากเรากำหนด JAVA_OPTS=-Djenkins.install.runSetupWizard=false จึงข้ามการตั้งค่าเริ่มต้นไป เราจึงทำการตั้งค่าเริ่มใหม่

~~ เมื่อเข้า http://localhost:9010/ แล้วจะเปิดหน้า dashboard ได้ทันที ยังไม่ได้หาวิธีตั้งค่า ไปใช้แบบที่ 1 ก่อน พิมพ์ไว้แค่ให้รู้ว่ามีตั้งค่าข้าม setup

---

---

### ตั้งค่า sonarqube

http://localhost:9020

#### เข้าใช้งาน และทำการเปลี่ยนร password

- default
  - Login: admin
  - Password: admin
- เข้า http://localhost:9020
- login -> reset password

เพียงเท่านี้เราก็ใช้งานได้แล้ว ต่อไปเราต้องทำการ setting ทำ gitlab jenkin sonarqube ทำงานร่วมกันได้
