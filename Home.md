# Features หลัก
- ค้นหาหลักสูตรของปริญญาโท

## UserFlow
![](https://github.com/Po-Pon/sw-dev-final/blob/main/wiki/01.png)

จากรูป User Flow ข้างต้น สามารถแบ่งขั้นตอนของผู้ใช้ในการค้นหาหลักสูตรปริญญาได้เป็นทั้งหมด 2 ขั้นตอน ดังนี้
1. ผู้ใช้เข้าสู่หน้าค้นหาหลักสูตรปริญญาโท
2. ผู้ใช้ทำการกรอกรายละเอียดหลักสูตรที่ต้องการค้นหา

## UI Flow
มีหน้า UI ที่เกี่ยวข้องอยู่ทั้งหมดเพียง 1 หน้า ได้แก่
1. หน้าค้นหาหลักสูตรปริญญาโท ที่ใช้ในการค้นหาหลักสูตรปริญญาโท

## Acceptance test
<p align="center">
<a href="https://github.com/Po-Pon/sw-dev-final/blob/main/wiki/02.png?raw=true"><img src="https://github.com/Po-Pon/sw-dev-final/blob/main/wiki/02.png?raw=true" /></a>
</p>

Case 1: การค้นหาหลักสูตรปริญญาโทนั้นจะมีการแสดงผลก็ต่อเมื่อผู้ใช้ใส่ input ที่เป็นชื่อคณะ ที่มีในฐานข้อมูล

Case 2: การค้นหาหลักสูตรปริญญาโทนั้นจะมีการแสดงผลก็ต่อเมื่อผู้ใช้ใส่ input ที่เป็นชื่อรอบรับสมัคร ที่มีในฐานข้อมูล

Case 3: การค้นหาหลักสูตรปริญญาโทนั้นจะมีการแสดงผลก็ต่อเมื่อผู้ใช้ใส่ input ที่เป็นชื่อโครงการ ที่มีในฐานข้อมูล

Case 4: การค้นหาหลักสูตรปริญญาโทนั้นจะมีการแสดงผลก็ต่อเมื่อผู้ใช้ใส่ input ที่เป็นชื่อหลักสูตร ที่มีในฐานข้อมูล

Case 5: การค้นหาหลักสูตรปริญญาโทนั้นจะมีการแสดงผลก็ต่อเมื่อผู้ใช้ใส่ input ที่เป็นชื่อคำค้นหาเพิ่มเติม ที่มีในฐานข้อมูล

Case 6: การค้นหาหลักสูตรปริญญาโทนั้นจะมีการแสดงผลก็ต่อเมื่อผู้ใช้ไม่ใส่ input จะเป็นการแสดงข้อมูลทุกหลักสูตรที่มีในฐานข้อมูล

Case 7: การค้นหาหลักสูตรปริญญาโทนั้นจะไม่มีการแสดงผลเมื่อผู้ใช้ใส่ input ที่เป็นชื่อคำค้นหาเพิ่มเติม เป็นชื่อที่ไม่มีในฐานข้อมูล

## Project management tool

* [Trello](https://trello.com/b/kK3x0cNy/finaldevtool62070134)

## Techical
### Frontend
1. ออกแบบ UI เป็นการออกแบบหน้าตา UI ของการทำงานต่างๆ ที่เกี่ยวข้องกับ Feature การค้นหาหลักสูตรปริญญาโท
2. ออกแบบ Business Logic เป็นการออกแบบตัว Frontend ให้ตอบสนองกับตัว Business ที่ต้องการจาก feature
3. ทำการเขียนโค้ดเพื่อพัฒนาหน้า UI ต่างๆขึ้นมา โดยในส่วนนี้จะใช้ Vue.JS 
4. ทำการทดสอบFrontend unit test, component test และ E2E test โดยทำในรูปแบบของ Automated test
5. ทำการ build และ deploy project ส่วนของ Frontend โดยใช้ docker

### Backend
1. ทำการวิเคราะห์และเลือกฟีเจอร์ที่ต้องการจะทำ Feature การค้นหาหลักสูตรปริญญาโท
2. ออกแบบ API Backend ห้ตอบสนองกับตัว Feature
3. ทำการเขียนโค้ดเพื่อ API โดยในส่วนนี้จะใช้ Express.js
4. ทำการทดสอบBackend unit test, component test และ E2E test โดยทำในรูปแบบของ Automated test
5. ทำการ build และ deploy project ส่วนของ Backend โดยใช้ docker

### Database
1. ทำการออกแบบ Database ในรูปแบบของ NoSQL
2. ทำการสร้าง Database ตามที่ได้ออกแบบ โดยใช้ MongoDB
3. ทำการเชื่อมต่อ Database เข้ากับ Backend

# sw-dev-final# วิธีการ run ผ่าน local
## frontend
  1. ทำการ clone
  2. ทำการ cd ไปที่ ./frontend
  3. ทำการพิมพ์คำสั่ง npm install
  4. ทำการพิมพ์คำสั่ง npm run dev เพื่อรัน
## backend
  1. ทำการ clone
  2. ทำการ cd ไปที่ ./backend
  3. ทำการพิมพ์คำสั่ง npm install
  4. ทำการพิมพ์คำสั่ง npm run build
  5. ทำการพิมพ์คำสั่ง npm run start
# วิธี build & deploy docker
## Frontend
  1. ทำการ clone github ลงเครื่องโดยใช้ github desktop
  2. ทำการพิมพ์ docker-compose -f docker-compose-build.yml build frontend
  3. ทำการพิมพ์ docker-compose -f docker-compose-deploy.yml up frontend -d
## Backend
  1. ทำการ clone github ลงเครื่องโดยใช้ github desktop
  2. ทำการพิมพ์ docker-compose -f docker-compose-build.yml build backend
  3. ทำการพิมพ์ docker-compose -f docker-compose-deploy.yml up backend -d

## Frontend & Backend
  1. ทำการ clone github ลงเครื่องโดยใช้ github desktop
  2. ทำการพิมพ์ docker-compose -f docker-compose-build.yml build
  3. ทำการพิมพ์ docker-compose -f docker-compose-deploy.yml up -d
