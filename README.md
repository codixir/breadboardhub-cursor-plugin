# breadboardhub for Cursor

breadboardhub turns your assistant into an electronics bench. It connects
Cursor to the breadboardhub MCP server (`https://www.breadboardhub.com/api/mcp`),
which runs a real circuit simulator (CircuitJS), electronics calculators, an AI
circuit designer that checks its own work, and a Verilog build and test bench
(Yosys). Every circuit comes with a link that opens it running live in your
browser, where you can change it.

With it, Cursor can:

- design a circuit, and an Arduino sketch for microcontroller projects, from a
  plain description;
- simulate a circuit and report the voltage across and current through each
  part, plus faults such as a short circuit or an LED over its current rating;
- sweep a circuit across values of one part (a supply voltage or a resistor)
  and show how the readings change;
- change a circuit in plain words, or explain what a part does;
- check a circuit for structural mistakes and find why a circuit you built
  does not work;
- write, build and test Verilog;
- run the calculators: resistor color code, LED resistor, 555 timer, voltage
  divider and more;
- set hardware and embedded C interview practice problems and grade answers;
- search the public designs shared on breadboardhub.

## Try it

- Use breadboardhub to design a series circuit with a 9V battery, a switch and
  a bulb, and simulate it.
- Design an LED circuit for a 5V Arduino pin and tell me the current through
  the LED.
- Make the two resistors in this circuit parallel and simulate it again.

## Signing in

Cursor asks you to sign in to breadboardhub (a free account) through OAuth the
first time a tool needs it. No API key or token goes in the configuration.

## What this plugin is

This repository holds configuration only: `.cursor-plugin/plugin.json`,
`mcp.json` (the address of the breadboardhub MCP server) and a logo. It
contains no code, no scripts and no install steps, so nothing from this
repository runs on your computer. Cursor connects to the remote server over
HTTPS; the tools run on breadboardhub's servers.

## What is sent, and what is kept

- Only what your assistant sends to a breadboardhub tool: the circuit text,
  Verilog, or the description you asked it to design. Cursor decides when to
  call a tool, and you can review each call.
- Your files, your workspace and your other conversations are not sent unless
  your assistant puts them into a tool call. Do not ask it to send secrets.
- Signing in uses OAuth with your breadboardhub account. No password or API
  key is stored in this configuration.
- What breadboardhub stores and for how long, and how to delete your account
  and data, is in the privacy policy: https://www.breadboardhub.com/privacy.

## Simulation is not a guarantee

Readings come from a circuit simulator and model ideal or simplified parts.
Check ratings, tolerances, heat and safety yourself before you build, and do
not rely on a simulation for mains voltage, batteries that can catch fire, or
anything safety critical. See the terms: https://www.breadboardhub.com/terms.

## Security

To report a security problem, see [SECURITY.md](SECURITY.md). Please do not
open a public issue for it.

## Licence and trademarks

The configuration files are under the MIT licence (see [LICENSE](LICENSE)).
The breadboardhub name and logo are not licensed for other uses. Cursor is a
trademark of its owner; this plugin is not affiliated with or endorsed by it.

Docs: https://www.breadboardhub.com/mcp. Support:
https://www.breadboardhub.com/contact. Privacy:
https://www.breadboardhub.com/privacy.
