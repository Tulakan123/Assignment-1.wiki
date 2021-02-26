1.เข้าสู่หน้า Local ที่ได้ Setting ไว้แล้วไปยังเมนู "Manage Jenkins"

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/1.PNG?raw=true)

2.เลือกเมนู "Manage Plugins"

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/2.PNG?raw=true)

3.ทำการค้นหา "robotframework" ที่ Available แล้วทำการติดตั้ง 

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/3.PNG?raw=true)

4.จากนั้นให้ย้อนกลับไปที่หน้าหลักเพื่อเลือกเมนู "Manage Item"

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/4.PNG?raw=true)

5.ใส่ชื่อว่า "robotframework" แล้วเลือก "Freestyle Project" จากนั้นกด OK

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/5.PNG?raw=true)

6.ตรงแถบชื่อ "Source Code Management" ให้ทำการใส่ URL Remote Repository ของเราที่ทำการสร้างเอาไว้ใน Github แล้วเลือก branch ที่เราใช้งานบนตัว Github

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/6.PNG?raw=true)

7.ในแถบของ "Build Triggers" ให้เลือก Option "Poll SCM" แล้วใส่ข้อมูลที่ช่อง Schedule ว่า "* * * * *" เพื่อทำให้ระบบทำการตรวจสอบ Source Code บน Repository ว่ามีการเปลี่ยนแปลงหรือใหม่ในทุกๆ 1 นาที

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/7.PNG?raw=true)

8.ในส่วนแถบ "Build" ให้เลือก Option เป็น "Execute Windows batch command" ตามด้วยคำสั่ง robot ./robotframework/test.robot (เป็นคำสั่งให้ Jenkins รัน test.robot) แล้วทำการกด Save เพื่อบักทึกข้อมูล จากนั้นระบบจะกลับมาสู่หน้า Board ที่เราทำการตั้งค่าให้ทำงานไว้เพื่อรอให้ระบบประมวลผล

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/8.PNG?raw=true)

9.แสดง Console Output ที่ทำการ Execute

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/9.PNG?raw=true)