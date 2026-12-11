
**Date:** November 27, 2026  
**Time:** 15:00 (CEST)  

#### Present:

Vadim Gubaidulin (SOLEIL)
Alexis Gamelin (SOLEIL)
Konstantinos Paraschou (DESY)
Teresia Olsson (HZB)
Guillaume Pichon (SOLEIL)
Jean-Luc Pons (ESRF)


#### Topics discussed

- Release 0.4.0 (before the end of the year):

    - Left to do
       -[x] Serialized magnets with trims (to review and to test [maybe can be applied to BESSY II]); 
       -[ ] Insertion device interface (will need new release of pyAT that includes newest InsertionDeviceKickmap changes)
            This is pending pyAT release. 
       -[x] Documentation (BBA example, unit conversion examples, etc)
            - Alexis started working on it (it could be ready next week); 
                - Element selection with new API;
                - Unit conversion is also in there; 
       -[x] ElementHolder API issue
    -[ ] Use accelerator-middle-layer@esrf.rf to announce new releases from now on. 

- Aggregators and magnets potential refurbishment (K. Paraschou).
    - A rework is needed on how magnets are represented in pyAML; 
    - Should be ideally done after the ESRF workshop; 

- Release 0.X.Y (1week before the ESRF workshop)

    - Insertion device feedforward tool
    - Standard set_and_wait() functionality
    - MeasurementTool improvements

- Recent pyAML test at SOLEIL

### Other
- Teresia is working on the issues leftover from configuration/validation rework.
- JLP: Tune setpoint in pyAML at the start is set to NaN -> this should be solved; 
- PM: environment for the workshop with a digital twin: 

#### Topics of the next meetings
- Feedbacks (simple slow orbit feedback, tune feedback) that are currently done via MML for some facilities
