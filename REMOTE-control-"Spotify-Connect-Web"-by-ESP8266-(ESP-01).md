Coming soon!!

Set Volume

	`String PostData = String("value=" + map(volume,0,100,0,65535));`
	`client.println("POST /api/playback/volume HTTP/1.1");`
	`client.println("Connection: close");`
	`client.println("Content-Type: application/x-www-form-urlencoded; charset=UTF-8");`
	`client.println("Host: [devicename]:4000");`
	`client.println("Accept-Encoding: gzip");`
	`client.println(String("Content-Length: ") + String(PostData.length()));`
	`client.println();`
	`client.println(PostData);`


Next -Perv - Play - Pause...

`String httpRequestGET(String url) {`
	`lastDataMills = -9000000;`
	`Serial.println(url);`
	`WiFiClient client;`
	`String msg = "";`
	`if (!client.connect([devicename], 4000)) {`
		`return "";`
	`}`


	`// This will send the request to the server`
	`client.println(String("GET ") + url + " HTTP/1.1");`
	`client.println(String("Host: ") + [devicename]);`
	`client.println(String("Connection: close"));`
	`client.println();`

	`unsigned long timeout = millis();`
	`while (client.available() == 0 && millis() - timeout < 5000) {}`
	`if (client.available() != 0)`
	`{`
		`msg = client.readString();`

	`}`
	`client.stop();`
	`return msg;`
`}`


As soon as I tested it I will share more information and the commented Sketch!

![Prototype](http://www2.hs-esslingen.de/~rojait00/downloads/img.jpg)

Current Sketch:
[ESP01Display.ino](http://www2.hs-esslingen.de/~rojait00/downloads/ESP01Display.ino)

Based on libraries:
Display: https://github.com/squix78/esp8266-oled-ssd1306

Keypad: https://www.youtube.com/watch?v=HE-PFaakFEE -> http://jlaservideo.com/project-downloads/

