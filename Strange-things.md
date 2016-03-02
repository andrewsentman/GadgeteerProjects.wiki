# Joystick

The correct orientation of the joystick has the text "Joystick 1.2" at the bottom.

### System.ArgumentException
https://www.ghielectronics.com/community/forum/topic?id=21251

When using the joystick, the following error may occur:
```c#
	#### Exception System.ArgumentException - 0x00000000 (1) ####
	#### Message: 
	#### Microsoft.SPOT.Hardware.AnalogInput::.ctor [IP: 0076] ####
	#### Gadgeteer.SocketInterfaces.NativeAnalogInput::set_IsActive [IP: 002e] ####
	#### Gadgeteer.SocketInterfaces.NativeAnalogInput::ReadVoltage [IP: 0005] ####
	#### Gadgeteer.SocketInterfaces.AnalogInput::ReadProportion [IP: 0004] ####
	#### Gadgeteer.Modules.GHIElectronics.Joystick::GetPosition [IP: 0008] ####
	#### _2DGame.Program::timer_Tick [IP: 0008] ####
	#### Microsoft.SPOT.DispatcherTimer::FireTick [IP: 0010] ####
	#### Microsoft.SPOT.Dispatcher::PushFrameImpl [IP: 0054] ####
	#### Microsoft.SPOT.Dispatcher::PushFrame [IP: 001a] ####
	#### Microsoft.SPOT.Dispatcher::Run [IP: 0006] ####
	#### Gadgeteer.Program::Run [IP: 001d] ####
A first chance exception of type 'System.ArgumentException' occurred in Microsoft.SPOT.Hardware.dll
Exception performing Timer operation
```
To solve this, add the following code to the beginning of ProgramStarted():
```c#
    Gadgeteer.Socket.SocketInterfaces.SetAnalogInputFactors(Gadgeteer.Socket.GetSocket(9, false, null, null), 3.3, 0.0, 12);
```

# Display
### Flicker
If the display flickers, it is because it is clearing the display before you redraw.
In ProgramStarted(), add:
```c#
displayTE35.SimpleGraphics.AutoRedraw = false;
```
After finishing drawing to the display, add:
```c#
displayTE35.SimpleGraphics.Redraw();
```

ksrock@eastsidecatholic.org