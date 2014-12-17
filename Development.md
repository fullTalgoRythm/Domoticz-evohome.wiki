If you have an HGI80 / HGS80 then this is probably a good place to do some evohome hacking. The evohome class in domoticz/hardware/evohome.cpp contains details about the messages used to communicate with evohome and the other devices that make up the system.

Debug logging can be turned on by setting m_bDebug=true in evohome.cpp which will allow you to see more detail about your system including the heat demand from the zones and the controller as well as when the relays turn on and off.

If you are a C++ programmer then extending should be fairly straightforward as the class has been abstracted. For example...

**Adding a new message handler**

    RegisterDecoder(cmdZoneWindow,boost::bind(&CEvohome::DecodeZoneWindow,this, _1));

**Sending a message can be done in a single line of code**

    AddSendQueue(CEvohomeMsg(CEvohomeMsg::pktreq,GetControllerID(),cmdZoneName).Add(nZone).Add(uint8_t(0)));

**Decoding messages**

_Reading the window function message (3 bytes)_

    uint8_t nWindow,nMisc;
    msg.Get(tsen.EVOHOME2.zone).Get(nWindow).Get(nMisc);

_Reading 2 dates 1 after the other starting at offset 10_

    CEvohomeDate edt,edt2;
    msg.Get(edt,10).Get(edt2);

_Reading the binding message_

    uint8_t nDevNo;
    uint16_t nCmd;
    CEvohomeID idDev;
    msg.Get(nDevNo).Get(nCmd).Get(idDev);
