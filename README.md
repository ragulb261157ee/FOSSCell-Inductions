{
  "version": 1,
  "author": "ESP32 Smart Induction Cooker Simulation",
  "editor": "wokwi",
  "parts": [
    {
      "type": "board-esp32-devkit-v1",
      "id": "esp",
      "top": 0,
      "left": 0,
      "attrs": {}
    },
    {
      "type": "wokwi-led",
      "id": "power",
      "top": -120,
      "left": 250,
      "attrs": {
        "color": "red",
        "label": "POWER"
      }
    },
    {
      "type": "wokwi-resistor",
      "id": "rp",
      "top": -70,
      "left": 250,
      "attrs": {
        "value": "220"
      }
    },
    {
      "type": "wokwi-led",
      "id": "h1",
      "top": -20,
      "left": 250,
      "attrs": {
        "color": "green",
        "label": "LEVEL 1"
      }
    },
    {
      "type": "wokwi-resistor",
      "id": "r1",
      "top": 30,
      "left": 250,
      "attrs": {
        "value": "220"
      }
    },
    {
      "type": "wokwi-led",
      "id": "h2",
      "top": 80,
      "left": 250,
      "attrs": {
        "color": "green",
        "label": "LEVEL 2"
      }
    },
    {
      "type": "wokwi-resistor",
      "id": "r2",
      "top": 130,
      "left": 250,
      "attrs": {
        "value": "220"
      }
    },
    {
      "type": "wokwi-led",
      "id": "h3",
      "top": 180,
      "left": 250,
      "attrs": {
        "color": "green",
        "label": "LEVEL 3"
      }
    },
    {
      "type": "wokwi-resistor",
      "id": "r3",
      "top": 230,
      "left": 250,
      "attrs": {
        "value": "220"
      }
    },
    {
      "type": "wokwi-led",
      "id": "h4",
      "top": 280,
      "left": 250,
      "attrs": {
        "color": "green",
        "label": "LEVEL 4"
      }
    },
    {
      "type": "wokwi-resistor",
      "id": "r4",
      "top": 330,
      "left": 250,
      "attrs": {
        "value": "220"
      }
    },
    {
      "type": "wokwi-led",
      "id": "h5",
      "top": 380,
      "left": 250,
      "attrs": {
        "color": "green",
        "label": "LEVEL 5"
      }
    },
    {
      "type": "wokwi-resistor",
      "id": "r5",
      "top": 430,
      "left": 250,
      "attrs": {
        "value": "220"
      }
    },
    {
      "type": "wokwi-ds18b20",
      "id": "temp",
      "top": 180,
      "left": -210,
      "attrs": {
        "temperature": "25"
      }
    },
    {
      "type": "wokwi-pushbutton",
      "id": "stop",
      "top": 350,
      "left": -210,
      "attrs": {
        "color": "red",
        "label": "E-STOP"
      }
    }
  ],
  "connections": [
    [
      "esp:2",
      "power:A",
      "green",
      []
    ],
    [
      "power:C",
      "rp:1",
      "green",
      []
    ],
    [
      "rp:2",
      "esp:GND.1",
      "black",
      []
    ],
    [
      "esp:16",
      "h1:A",
      "green",
      []
    ],
    [
      "h1:C",
      "r1:1",
      "green",
      []
    ],
    [
      "r1:2",
      "esp:GND.1",
      "black",
      []
    ],
    [
      "esp:17",
      "h2:A",
      "green",
      []
    ],
    [
      "h2:C",
      "r2:1",
      "green",
      []
    ],
    [
      "r2:2",
      "esp:GND.1",
      "black",
      []
    ],
    [
      "esp:18",
      "h3:A",
      "green",
      []
    ],
    [
      "h3:C",
      "r3:1",
      "green",
      []
    ],
    [
      "r3:2",
      "esp:GND.1",
      "black",
      []
    ],
    [
      "esp:19",
      "h4:A",
      "green",
      []
    ],
    [
      "h4:C",
      "r4:1",
      "green",
      []
    ],
    [
      "r4:2",
      "esp:GND.1",
      "black",
      []
    ],
    [
      "esp:21",
      "h5:A",
      "green",
      []
    ],
    [
      "h5:C",
      "r5:1",
      "green",
      []
    ],
    [
      "r5:2",
      "esp:GND.1",
      "black",
      []
    ],
    [
      "esp:4",
      "temp:DQ",
      "blue",
      []
    ],
    [
      "esp:3V3",
      "temp:VCC",
      "red",
      []
    ],
    [
      "esp:GND.1",
      "temp:GND",
      "black",
      []
    ],
    [
      "esp:25",
      "stop:1.l",
      "blue",
      []
    ],
    [
      "esp:GND.1",
      "stop:2.l",
      "black",
      []
    ]
  ]
}
