### Overview ###

```
                      RPI         
 |                   Flask                |  ===> | GPIO output via gpiozero Python-module |
---------------------------------------------------------------------------------------------
  ^     |             ^              |
  |  returns HTML     |           HTTP 200
 GET  (WebApp)       POST            |
  |     |        (via HTML-button)   |
  |     v             |              v
---------------------------------------------------------------------------------------------
              |  Client  | 

```

###  HTML-Buttons with the help of Skeleton framework

The HTML-page (or Jinja-Template) of the WebApp uses the button class of the Skeleton-Template. This class gives simple div-elements button behaviour (like hover effects).

I created two more CSS-classes for buttons. One is for aligning the vector-graphics inside the <div> element (.buttonIconAligner) and the second class defines the height of the button (x2Button in this case gives it a fixed height of 100px). The width and stacking of buttons is defined by Skeleton's grid, resulting in responsive behaviour.

```
<div class="four columns">
   <div class="button button-primary buttonIconAligner x2Button" onclick="enable('espressoX1')">
      <img src="{{url_for('static', filename='images/icons/espresso/4x2.svg')}}">
      <span class="buttonText">espresso</span>
   </div>
</div>
```

My JavaScript function enable() sends an HTTP-request via xhttp.open() and xhttp.send() to the Flask endpoint. Because of my way of reading the arguments inside Flask, I had to set the header of the xhttp-Object to _application/x-www-form-urlencoded_. The important part in that function looks like that:

```
xhttp.open("POST", "http://espresso:80/", true);
xhttp.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
xhttp.send("action="+action);
```

_espresso_ is the hostname I set for the RPi. But right now I included a fixed IP. This hostname style does not work if the HTTP-client has a custom DNS and does not use the wifi-router.

###  Data strucuture of button requests

My first idea was to define some kind of coffee-machine JSON semantics (see GitHub-Pages Intro). For fast deployment I use another approach right now. Maybe I introduce the JSON semantics as part of a RESTful API.

I created two dictionaries with (I hope) self explaining keys, one for the action and one for a status message. The dictionary helps to abstract the GPIO pins to their actual functions (like brewing espresso) and make the code more readable.

The value of each item is the related to a GPIO Pin. The RPi Zero's GPIO Pins are accessible via the LED()-function of the Python-module gpiozero. Each pin can be enabled and disabled via the LED(x).on() and LED(x).off().

My dictionaries look like this:

```
	# Turn machine on/off: blue wires
	outputs["onOff"] = LED(26)
	message["onOff"] = "Maschine faehrt hoch oder runter!"

	# Single espresso: white wires
	outputs["espressoX1"] = LED(19)
	message["espressoX1"] = "Einfacher Espresso im Bau!"
```

In concluson, transferring an HTML-button press via Flask to a button on the coffee-machine is as simple as:

```
@app.route("/", methods=['POST'])
def controlMachine():

	# possible actions = dictionary-keys

	action = request.form['action']
	print("Action: {}".format(action))

	# press button
	outputs[str(action)].on()

	# hold button for 200ms
	sleep(0.2)

	# release button
	outputs[str(action)].off()

	return str(message[str(action)])
```