## Procedure: S21
### Step1: open FieldFox N9950B and calibrate so that there is no lost in cable, using calibration kit
1. Connected the desired cable (Tx ant connect 1.5meter-female-1.5meter, Rx connect to 10 meter cable) – so Tx with cable length 3 meter, and Rx with cable length 10 meter
2. Setup before calibration
- Select mode = NA and select measure S21
- Select frequency 
> Start = 2.5 GHz, stop = 2.8 GHz \
> Measure -> output power = man => 3 dB \
> Sweep -> point -> 1001 
3. Calibrate with cal kit 85561A
- Cal -> mechanical cal
- Change cal type => 2 port SOLT
- Change DUT connector
> Port 1: 2.92 mm, female, cal kit 85561 A \
> Port 2: 2.92 mm, female, cal kit 85561 A
- Start calibrate
> Port 1: open, short, load \
> Port 2: open, short, load \
> Port 1-2: thru
3.1. Examine calibration result
- Check if start freq, stop freq, sweep point, and output power are correct as configure
- Check if it is the correct mode
- **S21 close to 0 (exp: -0.04) and stable, if not stable it could be from bad calibration**
- **S11 less than -40 dB and stable, if not stable it could be from bad calibration**

### Step 2 (optional): connect FieldFox to computer through LAN, for commanding FieldFox without interfering testing site
3.2.1. Connect LAN from computer to FieldFox
3.2.2. Check LAN status of FieldFox
- System -> configuration -> more -> LAN
3.2.3. Configure ethernet lan of computer to be in the same network circle with FieldFox
- Control panel -> network -> ethernet -> properties -> IPv4 
> IP address: 	192.168.0.1 \
> Subnet mask:	255.255.255.0 \
> Default GW:	157.56.104.1

### Step 3: placing equipment
1. Placing Tx pillar at origin location and placing Rx pillar 1 meter away from the Tx pillar
2. Calibrate each cable 
3. Connect calibrated cable to each pillar
4. Placing antenna to each pillar (Tx ant to Tx pillar and Rx ant to Rx pillar)
5. Measure Tx and Rx height from the ground
6. Take a photo of the set up

### Step 4: collecting S21 values
1. Make sure no one comes across or in between the testing site
2. At mode VNA, select measure S21
3. Scale -> autoscale
4. Hold
5. Save .s2p
6. After 10 times of .s2p files, save another file in .png

## Procedure: S11
### Step1: open FieldFox N9950B and calibrate so that there is no lost in cable, using calibration kit
1. Connected the desired cable to port 1
2. Calibrate with cal kit 85561A
- Select mode = NA and select measure S11
- Select frequency 
- Cal -> mechanical cal
- Change cal type => 1 port OSL
- Change DUT connector
> Port 1: 2.92 mm, female, cal kit 85561 A
- Start calibrate
> Port 1: open, short, load
3. Examine calibration result
- Check if start freq, stop freq, sweep point, output power correct as configure
- Check if it correct mode
- **S11 below -20 dB and stable, if not stable it could be from bad calibration**
