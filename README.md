<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Safety & Reliability Engineering Tutorial</title>
    <style>
        :root {
            --primary: #2c3e50;
            --accent: #3498db;
            --success: #27ae60;
            --bg: #f4f7f6;
        }
        body { 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            line-height: 1.6; 
            background-color: var(--bg);
            color: var(--primary);
            margin: 0;
            padding: 20px;
        }
        main { 
            max-width: 800px; 
            margin: auto; 
            background: white; 
            padding: 40px; 
            border-radius: 12px; 
            box-shadow: 0 4px 15px rgba(0,0,0,0.1); 
        }
        h1 { border-bottom: 3px solid var(--accent); padding-bottom: 10px; color: var(--primary); }
        h2 { color: var(--accent); margin-top: 30px; }
        
        .section { margin-bottom: 30px; padding: 20px; border: 1px solid #eee; border-radius: 8px; }
        
        /* Table Styling */
        table { width: 100%; border-collapse: collapse; margin: 20px 0; }
        th, td { border: 1px solid #ddd; padding: 12px; text-align: left; }
        th { background-color: #f8f9fa; }
        input[type="text"] { width: 90%; padding: 8px; border: 1px solid #ccc; border-radius: 4px; }

        /* Quiz Styling */
        .question-box { margin-bottom: 20px; }
        .options-group { display: flex; flex-direction: column; gap: 10px; margin-top: 10px; }
        label { cursor: pointer; padding: 10px; border: 1px solid #eee; border-radius: 5px; transition: 0.2s; }
        label:hover { background: #f0f7ff; }
        
        .calc-box { background: #eef2f3; padding: 15px; border-radius: 8px; font-family: monospace; }
        button { 
            background: var(--accent); color: white; border: none; 
            padding: 12px 25px; border-radius: 5px; cursor: pointer; 
            font-size: 16px; font-weight: bold; margin-top: 20px;
        }
        button:hover { background: #2980b9; }
        #result-area { margin-top: 20px; font-weight: bold; color: var(--success); }
    </style>
</head>
<body>

<main>
    <h1>Engineering Safety & Reliability Tutorial</h1>

    <section class="section">
        <h2>1. Abbreviations</h2>
        <table>
            <thead>
                <tr>
                    <th>Abbreviation</th>
                    <th>Full Meaning</th>
                </tr>
            </thead>
            <tbody>
                <tr><td>DOD</td><td><input type="text" placeholder="Department of Defense"></td></tr>
                <tr><td>AGREE</td><td><input type="text" placeholder="Advisory Group on Reliability of Electronic Equipment"></td></tr>
                <tr><td>FMEA</td><td><input type="text" placeholder="Failure Mode and Effects Analysis"></td></tr>
                <tr><td>IEEE</td><td><input type="text" placeholder="Institute of Electrical and Electronics Engineers"></td></tr>
                <tr><td>ISO</td><td><input type="text" placeholder="International Organization for Standardization"></td></tr>
                <tr><td>ALARP</td><td><input type="text" placeholder="As Low As Reasonably Practicable"></td></tr>
            </tbody>
        </table>
    </section>

    <section class="section">
        <h2>2. Hazard Identification</h2>
        <table>
            <thead>
                <tr>
                    <th>SOURCE</th>
                    <th>HAZARD</th>
                    <th>HARM CAUSED</th>
                </tr>
            </thead>
            <tbody>
                <tr><td>Object</td><td>Knife</td><td><input type="text" placeholder="Cuts / Lacerations"></td></tr>
                <tr><td>Material</td><td><input type="text" placeholder="Benzene / Radiation"></td><td>Leukemia</td></tr>
                <tr><td>Energy Source</td><td>Electricity</td><td><input type="text" placeholder="Electrocution / Burns"></td></tr>
                <tr><td>Condition</td><td><input type="text" placeholder="Wet Floor"></td><td>Slip, Fall</td></tr>
                <tr><td>Process</td><td>Welding</td><td><input type="text" placeholder="Flash burn / Respiratory issues"></td></tr>
            </tbody>
        </table>
    </section>

    <section class="section">
        <h2>3. Risk & Rate Analysis</h2>
        
        <fieldset class="question-box">
            <legend><strong>What is the individual risk of death per person per year for coal miners?</strong></legend>
            <div class="options-group">
                <label><input type="radio" name="q_coal" value="a"> 0.00002</label>
                <label><input type="radio" name="q_coal" value="b"> 0.0002</label>
                <label><input type="radio" name="q_coal" value="c"> 2</label>
                <label><input type="radio" name="q_coal" value="d"> 20000</label>
            </div>
        </fieldset>

        <fieldset class="question-box">
            <legend><strong>A Bus has a Fatal Accident Rate (FAR) of:</strong></legend>
            <div class="options-group">
                <label><input type="radio" name="q_bus" value="a"> 4</label>
                <label><input type="radio" name="q_bus" value="b"> 4 &times; 10<sup>8</sup></label>
                <label><input type="radio" name="q_bus" value="c"> 4 / 10<sup>8</sup></label>
                <label><input type="radio" name="q_bus" value="d"> None of the above</label>
            </div>
        </fieldset>
    </section>

    <section class="section">
        <h2>4. System Reliability Calculations</h2>
        <p>A PC consists of: MB (0.73), HD (0.84), PS (0.93), and CPU (0.76) in <strong>series</strong>.</p>
        <div class="calc-box">
            System Reliability ($R_s$) = $R_{MB} \times R_{HD} \times R_{PS} \times R_{CPU}$<br>
            System Unreliability ($Q_s$) = $1 - R_s$
        </div>
        <p><strong>Your Calculation ($Q_s$):</strong> <input type="text" id="unreliability_input" style="width: 100px;"></p>
        
        <button type="button" onclick="calculateResult()">Submit Tutorial for Review</button>
        <div id="result-area" aria-live="polite"></div>
    </section>
</main>

<script>
    function calculateResult() {
        // Simple Logic for the PC Unreliability
        const rs = 0.73 * 0.84 * 0.93 * 0.76;
        const qs = (1 - rs).toFixed(4);
        const userInput = document.getElementById('unreliability_input').value;
        
        let message = "Tutorial submitted! ";
        if(userInput == qs) {
            message += "Your unreliability calculation (0.5664) is correct!";
        } else {
            message += "Check your math: $Q_s$ should be approx " + qs;
        }
        
        document.getElementById('result-area').innerText = message;
    }
</script>

</body>
</html>
