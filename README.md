
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #080B2A;
  color: white;
  font-family: Arial, sans-serif;
  padding: 25px;
}

header {
  text-align: center;
  padding: 30px 10px;
}

header h1 {
  color: #00BFFF;
  font-size: 36px;
  text-shadow: 0 0 15px #00BFFF;
}

header p {
  color: #B9A5FF;
  margin-top: 10px;
}

.dashboard {
  background: #111844;
  border: 1px solid #6045FF;
  border-radius: 15px;
  padding: 20px;
  margin: 25px 0;
}

.modules {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
}

.module {
  background: linear-gradient(135deg, #14245B, #32166B);
  border: 1px solid #6045FF;
  border-radius: 12px;
  padding: 20px 10px;
  text-align: center;
  color: white;
}
