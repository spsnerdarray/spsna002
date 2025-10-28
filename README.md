# spsna002
CODESYS Projekt zur SPS Nerdarray Episode 21 


SControlWord_t
```PASCAL
TYPE SControlWord_t :
STRUCT
	Enable 		: BOOL;
	Start		: BOOL;
	Stop 		: BOOL;
	Direction 	: BOOL;
	
	(*  ControlWord
    Bit 0  = Freigabe
	Bit 1  = Stop
	Bit 2  = Start
	Bit 3  = Drehrichtung True=>Links
	Bit 4  = 
	Bit 5  = 
	Bit 6  = 
	Bit 7  = 
	Bit 8  = 
	Bit 9  = 
	Bit 10 = 
	Bit 11 = 
	Bit 12 = 
	Bit 13 = 
	Bit 14 = 
	Bit 15 = 
 *)
 
END_STRUCT
END_TYPE
```


SStatusWord_t
```PASCAL
TYPE SStatusWord_t :
STRUCT
	Enable 		: BOOL;
	Stop 		: BOOL;
	Direction 	: BOOL;
	N0			: BOOL;
	
(*  StausWord
    Bit 0  = Freigabe
	Bit 1  = Stop
	Bit 2  = Drehrichtung True=>Links
	Bit 3  = n=0
	Bit 4  = 
	Bit 5  = 
	Bit 6  = 
	Bit 7  = 
	Bit 8  = 
	Bit 9  = 
	Bit 10 = 
	Bit 11 = 
	Bit 12 = Error Bit 1
	Bit 13 = Error Bit 2
	Bit 14 = Error Bit 3
	Bit 15 = Error Bit 4
 *)
END_STRUCT
END_TYPE
```

GlobalConstants
```PASCAL
VAR_GLOBAL CONSTANT
	
	MAX_SET_POINT : REAL := 1600.0;
	MIN_SET_POINT : REAL := -1600.0;

	CYCLETIME : REAL := 0.02;

END_VAR
```

GlobalVariable
```PASCAL
VAR_GLOBAL

	SteuerWort : SControlWord_t;
	StatusWort : SStatusWord_t;
	Sollwert : REAL;
	Istwert : REAL;
	Freigabe : BOOL;
	
END_VAR
```

PLC_PRG
```PASCAL
PROGRAM PLC_PRG
VAR
	
	Inverter : FB_Inverter;

END_VAR

Inverter(
	enable := GlobalVariable.Freigabe, 
	setPoint	:= GlobalVariable.Sollwert,
	controlWord := GlobalVariable.SteuerWort,
	actValue => GlobalVariable.Istwert,
	statusWord => GlobalVariable.StatusWort
);

END_PROGRAM
```


FB_Inverter
```PASCAL
FUNCTION_BLOCK FB_Inverter
VAR_INPUT
	enable		: BOOL;
	setPoint	: REAL;
	controlWord : SControlWord_t;
	
	rampUp : REAL := 10.0;
	rampDown : REAL := 5.0;
	
END_VAR

VAR_OUTPUT
	actValue	: REAL;
	statusWord	: SStatusWord_t;
	actPosition : REAL;
END_VAR
VAR

	rampSpeedUp : REAL;
	rampSpeedDown : REAL;


END_VAR

IF enable THEN


	
	IF rampUp > 0.0 THEN
		rampSpeedUp := (GlobaleConstants.MAX_SET_POINT - GlobaleConstants.MIN_SET_POINT) / rampUp;
	ELSE
		rampSpeedUp := 999999.0;
	END_IF


	IF rampDown > 0.0 THEN
		rampSpeedDown := (GlobaleConstants.MAX_SET_POINT - GlobaleConstants.MIN_SET_POINT) / rampDown;
	ELSE
		rampSpeedDown := 999999.0;
	END_IF


	setPoint := LIMIT(GlobaleConstants.MIN_SET_POINT, setPoint, GlobaleConstants.MAX_SET_POINT);

	IF controlWord.Enable THEN
	
		IF controlWord.Stop THEN
			actValue := 0.0;
		ELSIF controlWord.Start THEN
			IF setPoint > actValue THEN
				actValue := actValue + rampSpeedUp * GlobaleConstants.CYCLETIME;
				IF actValue > setPoint THEN
					actValue := setPoint;
				END_IF
			
			ELSIF setPoint < actValue THEN
				actValue := actValue - rampSpeedDown * GlobaleConstants.CYCLETIME;
				IF actValue < setPoint THEN
					actValue := setPoint;
				END_IF
			END_IF
			//actValue := setPoint;
		ELSE
			actValue := 0.0;
		END_IF
	
		IF controlWord.Direction THEN
			actValue := setPoint * -1.0;
		END_IF
		
	
	ELSE
		actValue := 0.0;
	END_IF

	statusWord.Enable := controlWord.Enable;
	statusWord.Stop := controlWord.Stop;
	statusWord.N0 := (actValue <= 0.001 AND actValue >= -0.001);

ELSE

	actValue := 0.0;
	statusWord.Enable := FALSE;
	statusWord.Stop := TRUE;
	statusWord.N0 := TRUE;

END_IF 

statusWord.Direction := controlWord.Direction;

END_FUNCTION_BLOCK
```
