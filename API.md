##  Constructor
    TM1650(unsigned int aNumDigits = 4);
### Usage:
Creates an object to control the behavior of physical JCY device.
###  Parameters: 
Number of digits on the physical device.  
Default: 4  

##  Initialization methods
	void	init();
	void	clear();
### Usage:
Init initializes the TM1650 objects to the state right after construction.  
Clear clears the screen of TM1650 device.
###  Parameters: 
None  
Default: n/a  

	void	displayOn();
	void	displayOff();
	void	displayState(bool aState);
	void	displayString(char *aString);
	int 	displayRunning(char *aString);
	int 	displayRunningShift();
	void	setBrightness(unsigned int aValue = TM1650_MAX_BRIGHT);
	void	setBrightnessGradually(unsigned int aValue = TM1650_MAX_BRIGHT);
	inline unsigned int getBrightness() { return iBrightness; };

	void	controlPosition(unsigned int aPos, byte aValue);
	void	setPosition(unsigned int aPos, byte aValue);
	void	setDot(unsigned int aPos, bool aState);
	byte	getPosition(unsigned int aPos) { return iBuffer[aPos]; };
	inline unsigned int	getNumPositions() { return iNumDigits; };