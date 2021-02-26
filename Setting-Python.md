1.ไปที่หน้าหลักเพื่อเลือกเมนู "Manage Item"

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/Python/1.PNG?raw=true)

2.ใส่ชื่อว่า "python" แล้วเลือก "Freestyle Project" จากนั้นกด OK

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/Python/2.PNG?raw=true)

3.ตรงแถบชื่อ "Source Code Management" ให้ทำการใส่ URL Remote Repository ของเราที่ทำการสร้างเอาไว้ใน Github แล้วเลือก branch ที่เราใช้งานบนตัว Github

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/Python/3.PNG?raw=true)

4.ในแถบของ "Build Triggers" ให้เลือก Option "Poll SCM" แล้วใส่ข้อมูลที่ช่อง Schedule ว่า "* * * * *" เพื่อทำให้ระบบทำการตรวจสอบ Source Code บน Repository ว่ามีการเปลี่ยนแปลงหรือใหม่ในทุกๆ 1 นาที

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/Python/4.PNG?raw=true)

5.ในส่วนแถบ "Build" ให้เลือก Option เป็น "Execute Windows batch command" ตามด้วยคำสั่ง robot ./robotframework/test.robot (เป็นคำสั่งให้ Jenkins รัน test.robot) แล้วทำการกด Save เพื่อบักทึกข้อมูล จากนั้นระบบจะกลับมาสู่หน้า Board ที่เราทำการตั้งค่าให้ทำงานไว้เพื่อรอให้ระบบประมวลผล

![](https://github.com/Tulakan123/Assignment-1/blob/main/image_jenkins/Python/5.PNG?raw=true)

