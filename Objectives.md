# Requirements

##	Mission Requirements
The system shall be able to receive and decode AX.25 telemetry packets from amateur satellites.

##	Operational Requirements
### Input/Output Requirements
- [X]	The front-end of the system shall be protected from received energy exceeding the limits of the SDR (Software-Defined Radio)
- [X]	The input to an SDR Radio will use two separate polarizations to reduce losses in signal strength.
- [X] The front-end of the system will have lightning protection.
- [X]	The front-end of the system shall operate in simplex mode.

###	Interface Requirements
- [ ]	The device should have a waterfall display on a GUI that is adjustable by the user.
- [ ]	The user should be able to specify what frequency they want to interact with.
- [X]	There should be a GUI displaying the contents to a user containing the decoded information from an AX.25 signal.
- [ ]	The user should have the option to be able to control receptivity via manual antennae selection.
- [ ]	The system shall be accessible to a user operating the program with the option to focus on a particular frequency or satellite.

### Functional Requirements
- [X]	The system shall be designed to receive satellite signals from the Very High Frequency (VHF) band (145.8-146 MHz).
- [X]	The front-end should be able to filter interference from Verizon’s cell tower.
- [X]	The system will utilize Doppler correction to receive messages.
- [ ]	The system should indicate if the receiver can receive a strong signal from a satellite but cannot decode a message.
