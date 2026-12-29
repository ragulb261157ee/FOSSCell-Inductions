``cpp

#include <WiFi.h>

#include <WebServer.h>

#include <time.h>

// ==========================================

// 1. WIFI CONFIGURATION

// ==========================================

// 

const char* ssid = "WIFI";

const char* password = "WIFI_PASSWORD";

WebServer server(80);

// India Standard Time: UTC. 5 Hours 30 minutes

const long GMT_OFFSET = 19800;

const int DAYLIGHT_OFFSET = 0;

// ==========================================

// 2. GPIO CONFIGURATION

// ==========================================

const int powerLED = 18;

const int heatLEDs[] = {19, 21, 22, 23, 25};

int faultLED = 26;

// ==========================================

// 3. COOKER VARIABLES

// ==========================================

bool cookerOn =

bool autoMode = false;

bool emergencyStopped = false;

int heatLevel = 0;

float temperature = 25.0;

const float MAX_TEMPERATURE = 95.0;

const unsigned long MAX_ON_TIME = 30UL * 60UL * 1000UL;

long startTime = 0;

unsigned long previousTempUpdate = 0;

// ==========================================

// 4. DAILY SCHEDULE

// ==========================================

bool scheduleEnabled = false;

int scheduleHour = 7;

int scheduleMinute = 0;

int lastTriggeredDay = -1;

// ==========================================

// 5. POWER CONTROL

// ==========================================

void setHeatLevel(int level) {

heatLevel = constrain(level, 0, 5);

for (int i = 0; i < 5; i++) {

digitalWrite(heatLEDs[i],

cookerOn. & I < heatLevel ? Low);

}

}

void turnOffCooker() {

cookerOn = false;

heatLevel = 0;

digitalWrite(powerLED, LOW);

setHeatLevel(0);

}

void turnOnCooker() {

if (emergencyStopped) return;

cookerOn = true;

startTime = millis();

digitalWrite(powerLED, HIGH);

if (heatLevel == 0) {

heatLevel = 1;

}

setHeatLevel(heatLevel);

}

void emergencyStop() {

emergencyStopped = true;

turnOffCooker();

digitalWrite(faultLED, HIGH);

}

// ==========================================

// 6. TEMPERATURE SIMULATION

// ==========================================

// Simulates temperature increasing while heating.

// Replace this function with DS18B20 readings

// when installing the sensor.

void updateTemperature() {

if (millis(). PreviousTempUpdate < 1000) {

return;

}

previousTempUpdate = millis();

if (cookerOn) {

temperature += heatLevel * 0.15;

} else {

temperature -= 0.05;

}

temperature = constrain(temperature, 20.0, 110.0);

// temperature control

if (autoMode && cookerOn) {

if (temperature >= 90) {

setHeatLevel(1);

}

else if (temperature >= 75) {

setHeatLevel(2);

}

else if (temperature >= 50) {

setHeatLevel(3);

}

else {

setHeatLevel(5);

}

}

// Overheating protection

if (temperature >= MAX_TEMPERATURE) {

emergencyStop();

}

}

// ==========================================

// 7. SAFETY SYSTEM

// ==========================================

void checkSafety() {

if (cookerOn &&

millis(). StartTime >= MAX_ON_TIME) {

emergencyStop();

}

}

// ==========================================

// 8. DAILY SCHEDULER

// ==========================================

void checkSchedule() {

if (!scheduleEnabled || emergencyStopped) {

return;

}

struct tm timeInfo;

if (!getLocalTime(&timeInfo, 10)) {

return;

}

if (timeInfo.tm_hour == scheduleHour &&

timeInfo.tm_min ==. &

TimeInfo.tm_yday != lastTriggeredDay) {

lastTriggeredDay = timeInfo.tm_yday;

turnOnCooker();

}

}

// ==========================================

// 9. WEBPAGE

// ==========================================

const char webpage[] PROGMEM = R"rawliteral(

<!DOCTYPE html>

<html>

<head>

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Smart Cooker</title>

<style>

body {

font-family: Arial;

background: #101827;

color:

text-align: center;

padding: 15px;

}

.card {

background: #1e293b;

padding: 20px;

border-radius: 15px;

margin: 12px auto;

max-width: 420px;

}

button {

padding: 13px;

margin: 5px;

border: none;

border-radius: 8px;

font-size: 16px;

cursor: pointer;

}

.on { background: #16a34a; color: white; }

.off { background: #dc2626; color: white; }

.level { background: #2563eb; color: white; }

.stop { background: #991b1b; color: }

input {

padding: 10px;

margin: 5px;

border-radius: 6px;

max-width: 100px;

}

</style>

</head>

<body>

<h2>SMART INDUCTION COOKER</h2>

<div class="card">

<h3>Power Control</h3>

<button class="on" onclick="send('/on')">POWER ON</button>

<button class="off" onclick="send('/off')">POWER OFF</button>

</div>

<div class="card">

<h3>Heating Level</h3>

<div id="levels">

<button class="level" onclick="setLevel(1)">1</button>

<button class="level" onclick="setLevel(2)">2</button>

<button class="level" onclick="setLevel(3)">3</button>

<button class="level" onclick="setLevel(4)">4</button>

<button class="level" onclick="setLevel(5)">5</button>

</div>

</div>

<div class="card">

<h3>Automatic Temperature Mode</h3>

<button class="on" onclick="send('/auto?enabled=1')">

ENABLE

</button>

``

<button class="off" onclick="send('/auto?enabled=0')">

DISABLE

</button>

</div>

<div class="card">

<h3>Daily Schedule</h3>

<input type="time" id="scheduleTime" value="07:00">

<button class="on" onclick="schedule()">SET DAILY</button>

<button class="off" onclick="send('/schedule?enabled=0')">

CANCEL

</button>

</div>

<div class="card">

<h3>Live >

<p id="status">Connecting...</p>

</div>

<div class="card">

<h3>Emergency Stop</h3>

<button class="stop" onclick="send('/stop')">

EMERGENCY STOP

</button>

<button class="on" onclick="send('/reset')">

RESET FAULT

</button>

</div>

<script>

function send(path) {

fetch(path)

.then(r => r.text())

.then(t => console.log(t))

.catch(e => console.log(e));

}

function setLevel(n) {

send('/level?value=' + n);

}

function schedule() {

let t = document.getElementById('scheduleTime').value;

let parts = t.split(':');

send('/schedule?hour='. Parts[0] +

'&minute=' + parts[1] + '&enabled=1');

}

function refresh() {

fetch('/status)

.then(r => r.json())

.then(s => {

document.getElementById('status).innerHTML =

'Power: '. S.on ? 'ON' : 'OFF') +

'<br>Heat level:' + s.level +

'<br>Temperature:' + s.temperature.toFixed(1) +

' °C<br>Automatic mode: '. S.auto ? 'ON' : 'OFF') +

'<br>Fault:' + (s.fault ? 'YES' : 'NO');

})

.catch(e => {

document.getElementById('status).innerHTML =

'Connection lost';

});

}

setInterval(refresh, 1500);

refresh();

</script>

</body>

</html>

)rawliteral";

// ==========================================

// 10. HTTP ROUTES

// ==========================================

void setupRoutes() {

server.on("/", HTTP_GET, []() {

server.send_P(200, "text/html", webpage);

});

server.on("/on", HTTP_GET, []() {

turnOnCooker();

server.send(200, "text/plain", "Cooker ON");

});

server.on("/off", HTTP_GET, []() {

turnOffCooker();

server.send(200, "text/plain", "Cooker OFF");

});

server.on("/level", HTTP_GET, []() {

if (server.hasArg("value")) {

int value = server.arg("value").toInt();

if (value >= 1 && value <= 5) {

if (!turnOnCooker();

setHeatLevel(value);

}

}

server.send(200, "text/plain", "Level updated");

});

server.on("/auto", HTTP_GET, []() {

autoMode = server.arg("enabled") == "1";

server.send(200, "text/plain", "Auto mode updated");

});

server.on("/schedule", HTTP_GET, []() {

if (server.arg("enabled") == "0") {

scheduleEnabled = false;

}

else if (server.hasArg("hour"). &

Server.hasArg("minute")) {

int h = server.arg("hour").toInt();

int m = server.arg("minute").toInt();

if (h >= 0 && h <= 23 && m >= 0 && m <= 59) {

= h;

scheduleMinute = m;

scheduleEnabled = true;

lastTriggeredDay = -1;

}

}

server.send(200, "text/plain", "Schedule updated");

});

server.on("/stop", HTTP_GET, []() {

emergencyStop();

server.send(200, "text/plain", "EMERGENCY STOP");

});

server.on("/reset", HTTP_GET, []() {

if (temperature < MAX_TEMPERATURE &&

!cookerOn) {

emergencyStopped = false;

digitalWrite(faultLED, LOW);

}

server.send(200, "text/plain", "Reset checked");

});

server.on("/status", HTTP_GET, []() {

String json = "{";

json += "\"on\":". String(cookeron ? "true" : "false");

json += ",\"level\":" + String(heatLevel);

json += ",\"temperature\":". String(temperature);

json += ",\"auto\":" + String(autoMode ? "true" : "false");

json += ",\"fault\":". String(emergencystopped ? "true" : "false");

json += "}";

server.send(200, "application/json", json);

});

}

// ==========================================

// 11. SETUP

// ==========================================

void setup() {

Serial.begin(115200);

pinMode(powerLED, OUTPUT);

pinMode(faultLED, OUTPUT);

for (int i = 0; i < 5; i++) {

pinMode(heatLEDs[i], OUTPUT);

}

turnOffCooker();

digitalWrite(faultLED, LOW);

WiFi.begin(ssid, password);

Serial.print("Connecting to Wi-Fi");

while (WiFi.status() != WL_CONNECTED) {

delay(500);

Serial.print(".");

}

Serial.println("\nWi-Fi connected!");

Serial.print("Open this address: http://");

Serial.println(WiFi.localIP());

configTime(

GMT_OFFSET,

DAYLIGHT_OFFSET,

"pool.ntp.org",

"time.google.com"

);

setupRoutes();

server.begin();

Serial.println("Smart Cooker Server Started");

}

// ==========================================

// 12. MAIN LOOP

// ==========================================

void loop() {

server.handleClient();

updateTemperature();

checkSafety();

checkSchedule();

delay(5);

}
