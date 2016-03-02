# Joystick #
## System.ArgumentException ## (https://www.ghielectronics.com/community/forum/topic?id=21251)
When using the joystick, the following error may occur:
        &#35;&#35;&#35;&#35; Exception System.ArgumentException - 0x00000000 (1) &#35;&#35;&#35;&#35;
        &#35;&#35;&#35;&#35; Message: 
        &#35;&#35;&#35;&#35; Microsoft.SPOT.Hardware.AnalogInput::.ctor [IP: 0076] &#35;&#35;&#35;&#35;
        &#35;&#35;&#35;&#35; Gadgeteer.SocketInterfaces.NativeAnalogInput::set_IsActive [IP: 002e] &#35;&#35;&#35;&#35;
        &#35;&#35;&#35;&#35; Gadgeteer.SocketInterfaces.NativeAnalogInput::ReadVoltage [IP: 0005] &#35;&#35;&#35;&#35;
        &#35;&#35;&#35;&#35; Gadgeteer.SocketInterfaces.AnalogInput::ReadProportion [IP: 0004] &#35;&#35;&#35;&#35;
        &#35;&#35;&#35;&#35; Gadgeteer.Modules.GHIElectronics.Joystick::GetPosition [IP: 0008] &#35;&#35;&#35;&#35;
        &#35;&#35;&#35;&#35; _2DGame.Program::timer_Tick [IP: 0008] &#35;&#35;&#35;&#35;
        &#35;&#35;&#35;&#35; Microsoft.SPOT.DispatcherTimer::FireTick [IP: 0010] &#35;&#35;&#35;&#35;
        &#35;&#35;&#35;&#35; Microsoft.SPOT.Dispatcher::PushFrameImpl [IP: 0054] &#35;&#35;&#35;&#35;
        &#35;&#35;&#35;&#35; Microsoft.SPOT.Dispatcher::PushFrame [IP: 001a] &#35;&#35;&#35;&#35;
        &#35;&#35;&#35;&#35; Microsoft.SPOT.Dispatcher::Run [IP: 0006] &#35;&#35;&#35;&#35;
        &#35;&#35;&#35;&#35; Gadgeteer.Program::Run [IP: 001d] &#35;&#35;&#35;&#35;
    A first chance exception of type 'System.ArgumentException' occurred in Microsoft.SPOT.Hardware.dll
    Exception performing Timer operation
To solve this, add the following code to the beginning of ProgramStarted():
    Gadgeteer.Socket.SocketInterfaces.SetAnalogInputFactors(Gadgeteer.Socket.GetSocket(9, false, null, null), 3.3, 0.0, 12);