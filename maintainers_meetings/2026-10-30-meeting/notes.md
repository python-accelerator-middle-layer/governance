
**Date:** October 30, 2026  
**Time:** 15:00 (CEST)  

#### Present:

Alexis Gamelin (SOLEIL)
Jean-Luc Pons (ESRF)
Teresia Olsson (HZB)
Patrick Madela (SOLEIL)
Vadim Gubaidulin (SOLEIL)

#### Topics discussed


- Teresia's configuration issues
    - work-in-progress; all fixes will go to a dedicated branch

- Any info to share from the steering committee's meeting (the morning of the same day)
    - Not possible to ban unknown contibutors
    - Possible other settings
    - Alexis will reopen some of the issues

- Serialized magnet issue (if not resolved) #461
    - 1/3 of the work is done, two sub-issues remaining

- Transfer line funcitonality
    - Dispersion free steering was done with transfer line on ESRF. The measurement went well; 
        - BPM averaging pull request is related to this
        - Digital twin also know supports transfer lines
    - Overall it works but pyAML evolution is necessary. 
- Injection simulation is currently not possible because there are no pulsed magnets

- Unit conversion #350
    - Two issues
        - Unit conversion on set() to SI (utility lower priority)
        - Unit conversion on DeviceAccess level to me able to use Hz (higher priority, blocking) (described by JLP in an issue)

#### Topics of the next meetings

