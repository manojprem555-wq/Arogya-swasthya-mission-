# Arogya-swasthya-mission-
Health care services 
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <title>आरोग्य स्वास्थ्य मिशन</title>
    <style>
        body { font-family: sans-serif; margin: 20px; }
        .panel { display: none; padding: 20px; border: 1px solid #ccc; }
        .active { display: block; }
        .form-group { margin-bottom: 15px; }
    </style>
</head>
<body>

    <h1>आरोग्य स्वास्थ्य मिशन</h1>
    
    <div>
        <button onclick="showPanel('admin')">एडमिन लॉगिन</button>
        <button onclick="showPanel('associate')">एसोसिएट लॉगिन</button>
    </div>

    <!-- एडमिन पैनल -->
    <div id="adminPanel" class="panel">
        <h2>एडमिन कंट्रोल पैनल</h2>
        <p>लाइफटाइम फ्री मॉडल: सक्रिय</p>
        <div class="form-group">
            <label>पेशेंट शुल्क निर्धारित करें:</label>
            <input type="number" id="patientFee" value="0">
            <button onclick="updateFee()">अपडेट करें</button>
        </div>
        <h3>एसोसिएट हायरार्की</h3>
        <ul id="associateList">
            <li>मुख्य एसोसिएट - दिल्ली</li>
        </ul>
    </div>

    <!-- एसोसिएट पैनल -->
    <div id="associatePanel" class="panel">
        <h2>एसोसिएट डेटा एंट्री</h2>
        <form onsubmit="submitPatient(event)">
            <div class="form-group">
                <label>पेशेंट का नाम:</label>
                <input type="text" id="patientName" required>
            </div>
            <div class="form-group">
                <label>आयु:</label>
                <input type="number" id="patientAge" required>
            </div>
            <button type="submit">डेटा सेव करें</button>
        </form>
    </div>

    <script>
        function showPanel(role) {
            document.getElementById('adminPanel').classList.remove('active');
            document.getElementById('associatePanel').classList.remove('active');
            if(role === 'admin') document.getElementById('adminPanel').classList.add('active');
            if(role === 'associate') document.getElementById('associatePanel').classList.add('active');
        }
        function updateFee() {
            const fee = document.getElementById('patientFee').value;
            alert('पेशेंट शुल्क अपडेट किया गया: ' + fee);
        }
        function submitPatient(e) {
            e.preventDefault();
            alert('पेशेंट का डेटा सफलतापूर्वक दर्ज किया गया।');
        }
    </script>
</body>
</html>
✅
