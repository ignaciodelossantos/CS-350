# CS 350 — Emerging Systems Architectures and Technologies

## Portfolio README

**Author:** Ignacio De Los Santos  
**Institution:** Southern New Hampshire University  
**Course:** CS 350 — Emerging Systems Architectures and Technologies

\---

## Artifacts Included in This Portfolio

|File|Description|
|-|-|
|`Milestone3.py`|Morse code transmitter using a state machine, two LEDs, a button, and a 16x2 LCD on a Raspberry Pi|
|`Thermostat.py`|Fully functional smart thermostat using a state machine, temperature/humidity sensor, serial communication, and a 16x2 LCD on a Raspberry Pi|

\---

## Project Summary

Both artifacts came out of a single, running project that grew across the course: building real, physical hardware-connected systems on a Raspberry Pi using Python.

The **Morse Code Transmitter** (Milestone 3) tackled the problem of translating a text message into timed LED flashes that follow the conventions of international Morse code. The Red LED blinked for dots, the Blue LED blinked for dashes, and a button toggled the active message between SOS and OK. The challenge was getting all the timing right — dots at 500ms, dashes at 1500ms, pauses between symbols, pauses between letters, pauses between words — while also keeping the button responsive at all times. I solved that by running the transmission loop in a background daemon thread so the main thread could stay free to handle button input at any moment, even mid-message.

The **Thermostat** (the final project) expanded on that same architecture to solve a more complex real-world problem: a prototype smart thermostat that could control heating and cooling based on a real temperature reading. It needed to manage three states (off, heat, cool), respond to three separate buttons, show a live clock and alternating temperature readout on an LCD, and transmit a status report over a serial connection every 30 seconds to an external temperature server. The key challenge here was keeping the display, the serial output, the LED control, and the button responses all running at the same time without blocking each other — something I handled again with threading.

\---

## What I Did Particularly Well

The thing I'm most proud of in both projects is how I used **state machines** to keep complexity manageable. It would have been easy to write a long, tangled series of if/else branches to handle the different modes and transitions in each project. Instead, I used the `statemachine` library to define explicit states and clean transitions between them. This meant that each state's behavior was isolated in its own `on\_enter\_` and `on\_exit\_` methods, so I could read, test, and debug one state at a time without touching the others.

I also handled **threading correctly**. Both projects needed work happening in the background — either transmitting Morse code or updating the display every second — while the main program stayed available to handle button presses. I used Python's `Thread` class with daemon threads in Milestone 3 and a managed display thread in the Thermostat, which let each part of the program do its job independently without one piece blocking another.

My **commenting and documentation** are also something I worked hard to get right. Every class, method, and significant block of logic has a descriptive comment that explains not just what the code does, but why it does it that way. That was a deliberate choice — I wanted someone reading this code for the first time to be able to understand the design decisions without having to reverse-engineer them.

\---

## Where I Could Improve

Looking back honestly, there are a few things I would do differently.

The `transmit` method in Milestone 3 calls `self.send("doDot")` and `self.send("doDot")` twice in a row for every dot, and the same for dashes and pauses. That works because the state machine transitions on/off with each call, but it is easy to misread and not immediately obvious why each event is triggered twice. I would refactor that into a small helper method — something like `playDot()` or `playDash()` — that wraps both sends internally and gives a cleaner, more readable call site.

In the Thermostat, the `manageMyDisplay` method is doing a lot. It handles the display update, the alternating readout logic, the counter for when to send the serial update, and the light refresh — all in one loop. That's a lot of responsibility for one function. If I were writing this again, I would separate the serial communication concern into its own method that gets scheduled independently, which would make each piece easier to test and modify.

\---

## Tools and Resources I'm Adding to My Support Network

This course significantly expanded the toolkit I can reach for on future projects:

* **Raspberry Pi GPIO programming with `gpiozero`** — I now have hands-on experience wiring and controlling physical components (LEDs, buttons, PWM outputs) from Python code, which opens up a whole class of embedded systems projects I could not have done before.
* **`statemachine` library** — Formal state machines are a design pattern I'll carry into any project that has complex mode or flow management. They make the structure visible and testable in a way that chains of conditionals don't.
* **`adafruit\_ahtx0` and I2C sensor integration** — Reading real sensor data over I2C and converting it into something actionable (like driving a thermostat's behavior) is a skill that transfers directly to IoT work.
* **`pyserial` for UART communication** — Sending structured data over a serial port is a foundational skill for embedded and IoT systems where devices need to talk to each other.
* **Threading in Python** — I learned how to delegate long-running tasks to background threads properly, including how to use daemon threads and clean shutdown flags so programs exit gracefully instead of hanging.

\---

## Skills That Will Transfer to Other Projects

Several specific things I built in this course will carry directly into future work:

**State machine design** is the most transferable skill. Whether I am building a UI flow, a game loop, a network protocol handler, or a hardware controller, the pattern of defining explicit states and clean transitions between them leads to code that is easier to reason about and safer to modify. That design thinking transfers anywhere.

**Separating I/O from logic** is another. In both projects, I kept hardware control (the LEDs, the display, the sensor) wrapped in class methods rather than scattered through the main logic. That separation made it straightforward to change, for example, which GPIO pin a component used without touching the state machine logic at all.

**Thread management for responsive UIs and event handling** is a pattern I'll use in any project where background work needs to happen without blocking user interaction — which describes a large portion of real-world software.

**Reading and transforming sensor data** — converting raw Celsius to Fahrenheit, flooring it for a clean integer comparison, feeding it into a decision — is exactly the kind of data pipeline thinking that applies in web backends, analytics code, and data science work as much as it does in embedded systems.

\---

## How I Made This Project Maintainable, Readable, and Adaptable

I made a few deliberate choices throughout both projects to keep the code in good shape for future modifications.

**Encapsulation through classes.** Rather than writing global functions that reach directly into hardware, I wrapped everything in classes — `ManagedDisplay` for the LCD, `CWMachine` and `TemperatureMachine` for the state machines. If the hardware wiring changes (say, the LCD moves to different GPIO pins), the change is isolated to one `\_\_init\_\_` method rather than scattered across the program.

**A single `DEBUG` flag.** Both programs have a single `DEBUG = True` constant at the top. Every status print in the program checks that flag before printing. Turning off all debug output is a one-character change in one place, not a search-and-delete across dozens of print calls. That makes the programs production-ready without requiring any code surgery.

**A Morse code dictionary.** Rather than hard-coding the timing for SOS or OK specifically, I built a general-purpose dictionary that can encode any letter, number, or punctuation mark. Changing the transmitted message to something entirely different requires changing one string, not rewriting any logic.

**Named constants for timing and configuration.** The dot duration, dash duration, and pause durations are all defined as `sleep()` arguments in the state handlers rather than magic numbers scattered through the transmission logic. Adjusting the speed of the Morse code output is a matter of changing a handful of clearly-labeled values.

**Clean shutdown paths.** Both programs use an `endTransmission` or `endDisplay` flag that the main thread sets on Ctrl-C, which lets the background threads exit cleanly at the end of their current loop iteration rather than being killed mid-operation. That means the display is always cleared and the hardware is left in a known state when the program exits.

Taken together, these choices mean that someone picking up either file for the first time — including me in six months — can understand what it does, know where to make a change, and trust that making that change in one place will not break something unexpected somewhere else.

