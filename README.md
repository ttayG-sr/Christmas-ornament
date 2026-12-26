# Christmas Ornament
A flute/christmas themed blinking PCB with 10 chasing LED lights with controllable speed!

# PCB
<img width="380" height="628" alt="Screenshot 2026-12-26 at 1 24 42 AM" src="https://github.com/user-attachments/assets/adf05587-cb94-4770-8d86-bad7151b6b5c" />

<img width="436" height="625" alt="Screenshot 2026-12-26 at 1 25 19 AM" src="https://github.com/user-attachments/assets/a05a5eb8-df0c-4db8-a899-9dc863025a31" />

# Schematic

<img width="712" height="495" alt="Screenshot 2026-12-26 at 1 25 45 AM" src="https://github.com/user-attachments/assets/95bc77fd-74c6-4087-9401-179c3c39d20b" />

# What it is

This is a Christmas ornament(that's what the hole is for near the top under the capacitor) in the shape of a flute wearing a Christmas hat! It kind of lost its originality after all the components and stuff, but that's beside the point... 

Anyway, it uses an NE555P as an oscillator, or, simply put, a timer to control the LEDs. The 10 LED's are made controllable through the CD4017 decade counter, which switches the LED's in order. The resistors are there to make sure the LEDs don't blow, and so the speed is controllable through the potentiometer, and the capacitors serve as part of the timing circuit.

This is all controlled by just a battery and no code or microcontroller!

Oh, and here is the inspiration: 

<img width="254" height="494" alt="Screenshot 2026-12-20 at 5 33 03 PM" src="https://github.com/user-attachments/assets/8e6c4049-0463-46f3-8b05-5247e4fdac95" />


# Bill of Materials 

- 10 LEDs - 
  - 4 Yellow $0.32 https://www.digikey.com/en/products/detail/lumimax-optoelectronic-technology/LEDDC-3YEL/26680698?s=N4IgjCBcoLQCxVAYygMwIYBsDOBTANCAG4B2aWehA9lANrgDMAHAKwsAMIAuoQA4AuUECAC%2BYoA 
  - 3 Red $0.24 https://www.digikey.com/en/products/detail/lumimax-optoelectronic-technology/LEDDC-3RED/26680587?s=N4IgjCBcoMwOxVAYygMwIYBsDOBTANCAPZQDaIMAnAKwBMYlIAuoQA4AuUIAyuwE4BLAHYBzEAF9CAFgBsiECkgYcBYmXBwADDBlyWIDl16DREwjMbQFaLHkIlI5KWDAAOSgn2HIPfsLHikiC06pi4ACYABMzm8gLhXAC0YJoQbJw%2BIIQAjuwAnlwwWSD5rLhc6NgogUA 
  - 3 Green $0.24 https://www.digikey.com/en/products/detail/lumimax-optoelectronic-technology/LEDDC-3GRE/26680742?s=N4IgjCBcoLQCxVAYygMwIYBsDOBTANCAG4B2aWehA9lANrgDMAHAKwsAMIAuoQA4AuUECAC%2BYoA $0.24
- 1 Potentiometer 50K Ohms $2.19 https://www.digikey.com/en/products/detail/vishay-sfernice/T93YA503KT20/1587723?s=N4IgjCBcoEwAwA4CsVQGMoDMCGAbAzgKYA0IA9lANohJwAEA1gPIAWAtviALqkAOALlBABVAHYBLfk0wBZQtnwBXAE6EQAX3WkYVEABUAnAGYAmgEFu6oA
- 1 CD4017BE Decade Counter $1.39 https://www.digikey.com/en/products/detail/texas-instruments/CD4017BE/67253?s=N4IgTCBcDaIMYBMAsAGAjAdgEIFEQF0BfIA
- 1 NE555P Timer $0.74 https://www.digikey.com/en/products/detail/texas-instruments/NE555P/277057?s=N4IgTCBcDaIHIFECsKAKIC6BfIA
- Resistors
  - 1 470 Ohm $1.95 https://www.digikey.com/en/products/detail/vishay-beyschlag-draloric-bc-components/MBB0207VD4700BC100/28262072?s=N4IgjCBcpgbFoDGUBmBDANgZwKYBoQB7KAbRAGYwB2MATgAYQBdAgBwBcoQBldgJwCWAOwDmIAL4EALPGghkkdNnxFSIWlICs8FiA5deg0RIIAmegA5NCPZ0ggAqkIHsA8igCyONFgCufHBACXy5XAAsAWywgkAi0AA8uKSpGAgjhJJSJSRBTNQCsASx2Qj5mcSA
  - 1 1k Ohm $1.95 https://www.digikey.com/en/products/detail/vishay-beyschlag-draloric-bc-components/MBB0207VD1001BC100/7350409?s=N4IgjCBcoEwAwA4CsVQGMoDMCGAbAzgKYA0IA9lANrgAEA1gPIAWAtviALqkAOALlCACqAOwCWvBpgCyhbPgCuAJ0IgAvqQC0AFlQgMkHARIgAbsKx4ipCpGoBmMEgDscTj36QQa1aqA
- Capacitors
  - 1 uF Electrolytic Capacitor $0.07 https://www.digikey.com/en/products/detail/lumimax-optoelectronic-technology/AEC1M50V0511/18099831?s=N4IgjCBcpgbFoDGUBmBDANgZwKYBoQB7KAbRAGYBOAJnOoAYQBdAgBwBcoQBldgJwCWAOwDmIAL4EALPGghkkdNnxFS4cgA56G5m06Qe-YWMkhYlBPNSZcBYpDJSwYDZQDsukBy69BoiQQArNqWCkq2qg4gGlKunt4GvsYBIAxSFnIJIACqQgLsAPIoALI4aFgArnw4IAQVXACtAGK1IAC2aAAeXBAEbcI9EqbUauwAFnyEFSJjAARjhBg4szhLiPyLAJ7sAoiziGisiPmEfFjM4kA
  - 1 0.01uF Ceramic Capacitor $0.31 https://www.digikey.com/en/products/detail/vishay-beyschlag-draloric-bc-components/D103M29Z5UH6UJ5R/2830060?s=N4IgjCBcoCwGxVAYygMwIYBsDOBTANCAPZQDa4A7BQMwAMIAuoQA4AuUIAyqwE4CWAOwDmIAL6EArLQAciECkgYcBYmXDUKMCExBsO3fsLGEATLRgBOOQqV5CJSOVoA6WmAAEAVoBijFu0gQAFUBPlYAeVQAWVx0bABXHlxjEABaCGh5NCw7VUcQCQQGUXEQEzVWAAseInihSvdKokxcdyRcHnQAWz4kNvRmJDCiHmxGUSA
- 1 2 pin connector $0.75 https://www.digikey.com/en/products/detail/3m/929647-02-02-EU/3832989?s=N4IgjCBcoGwJxVAYygMwIYBsDOBTANCAPZQDaIALGGABxwDsIAuoQA4AuUIAyuwE4BLAHYBzEAF9CNGohApIGHAWJlwAJjABmNTGZtOkHv2FjJIOAAZZ8xXkIlI5TXBgwArHpAcuvQaImEbmBq1mhYdiqOIJr0Wm6ant6GviYB4PSWoQrhyg7kDDqJBkZ%2BpoQAtCHQclD8AK65qh5MZuUI1fL1jVEJhBAtFRAdYUr2qmAILWZV5GoABKzCc0hEQkK4SOxEfMziQA
- 5 PCBs $8.10 from JLCPCB with Gerbers before shipping

Around $20 before shipping for everything
