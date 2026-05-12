<html lang="th">
<head>
    <meta charset="UTF-8">
    <title>Pranburi Color Lab - Active Learning</title>
    <style>
        body { font-family: 'Sarabun', sans-serif; background-color: #f0f8ff; display: flex; flex-direction: column; align-items: center; padding: 20px; }
        .container { background: white; padding: 30px; border-radius: 15px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); text-align: center; max-width: 600px; }
        .color-well { display: flex; justify-content: center; gap: 20px; margin: 20px 0; }
        .circle { width: 80px; height: 80px; border-radius: 50%; border: 3px solid #ddd; cursor: pointer; transition: transform 0.2s; }
        .circle:hover { transform: scale(1.1); }
        #result-circle { width: 120px; height: 120px; border-radius: 50%; border: 5px solid #333; margin: 20px auto; display: flex; align-items: center; justify-content: center; font-weight: bold; color: #fff; text-shadow: 1px 1px 2px #000; }
        .local-info { margin-top: 20px; padding: 15px; background: #e3f2fd; border-left: 5px solid #2196f3; text-align: left; }
        button { padding: 10px 20px; background: #ff5722; color: white; border: none; border-radius: 5px; cursor: pointer; }
    </style>
</head>
<body>

<div class="container">
    <h2>🧪 ห้องแล็บผสมสี: อัตลักษณ์ปราณบุรี</h2>
    <p>เลือกผสมสีแม่สี เพื่อสร้างโทนสีจากธรรมชาติในท้องถิ่น</p>

    <div class="color-well">
        <div class="circle" style="background: red;" onclick="mix('red')"></div>
        <div class="circle" style="background: yellow;" onclick="mix('yellow')"></div>
        <div class="circle" style="background: blue;" onclick="mix('blue')"></div>
    </div>

    <div id="result-circle">ว่างเปล่า</div>
    <p id="color-name">ผลลัพธ์: -</p>

    <div class="local-info" id="info-box">
        <strong>💡 เกร็ดความรู้ท้องถิ่น:</strong><br>
        คลิกที่แม่สีด้านบนเพื่อเริ่มต้นการผสมสี
    </div>
    
    <br>
    <button onclick="resetLab()">ล้างหลอดทดลอง</button>
</div>

<script>
    let selectedColors = [];

    function mix(color) {
        if (selectedColors.length < 2) {
            selectedColors.push(color);
        }
        updateResult();
    }

    function updateResult() {
        const res = document.getElementById('result-circle');
        const name = document.getElementById('color-name');
        const info = document.getElementById('info-box');

        if (selectedColors.length === 1) {
            res.style.background = selectedColors[0];
            res.innerText = "รออีก 1 สี";
        } else if (selectedColors.length === 2) {
            const mixKey = selectedColors.sort().join('+');
            let finalColor = '';
            let localText = '';

            switch(mixKey) {
                case 'red+yellow':
                    finalColor = 'orange';
                    localText = "<b>สีส้ม:</b> เหมือนสีของพระอาทิตย์ตกที่ชายหาดปราณบุรี หรือสีของกุ้งแห้งคัดเกรดของดีปากน้ำปราณ!";
                    break;
                case 'blue+yellow':
                    finalColor = 'green';
                    localText = "<b>สีเขียว:</b> สีของใบโกงกางในวนอุทยานปราณบุรี แหล่งเรียนรู้ระบบนิเวศที่สำคัญของเรา";
                    break;
                case 'blue+red':
                    finalColor = 'purple';
                    localText = "<b>สีม่วง:</b> สีจากดอกอัญชันที่ชาวบ้านนิยมปลูก นำมาทำน้ำสมุนไพรต้อนรับนักท่องเที่ยว";
                    break;
                default:
                    finalColor = '#ccc';
                    localText = "ลองผสมสีที่แตกต่างกันดูสิ!";
            }
            
            res.style.background = finalColor;
            res.innerText = "สำเร็จ!";
            name.innerText = "ผลลัพธ์: " + finalColor;
            info.innerHTML = "<strong>💡 การเชื่อมโยงท้องถิ่น:</strong><br>" + localText;
        }
    }

    function resetLab() {
        selectedColors = [];
        document.getElementById('result-circle').style.background = 'transparent';
        document.getElementById('result-circle').innerText = 'ว่างเปล่า';
        document.getElementById('color-name').innerText = 'ผลลัพธ์: -';
        document.getElementById('info-box').innerHTML = '<strong>💡 เกร็ดความรู้ท้องถิ่น:</strong><br>คลิกที่แม่สีด้านบนเพื่อเริ่มต้นการผสมสี';
    }
</script>

</body>
</html>
