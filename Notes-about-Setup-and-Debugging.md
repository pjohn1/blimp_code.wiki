# Random notes

## Parts

- balloons: [link](https://www.amazon.com/PartyWoo-Balloons-Birthday-Decorations-Wedding/dp/B0CJB5K7NW/[…]d=5c4cf8a6cfc43a46ba95d5402cb30338&qid=1762552230&sr=8-3&th=1)
- brushed DC motors: [link](https://www.amazon.com/Coliao-Coreless-19000KV-Propeller-Quadcopter/dp/B0CHYDJMF2/ref=pd_sbs_d_sccl_1_3/130-3221543-4849754?pd_rd_w=sS4hC&content-id=amzn1.sym.aa738fbd-ad05-4d11-aae2-04b598db6305&pf_rd_p=aa738fbd-ad05-4d11-aae2-04b598db6305&pf_rd_r=EWBHQ33B8M7HCWCGCBG6&pd_rd_wg=ot6zW&pd_rd_r=2ebdcc6e-df37-43b0-aa60-379a20ac72f1&pd_rd_i=B0CHYDJMF2&psc=1)
- propellors: 
- voltage limiter (for prototype 0):  

## Debug

### Motor command being written but not sent

1. Check that the USBs are plugged in and attached to the system and the blimps have their batteries plugged in and charged
2. Unplug and replug the blimp batteries
3. Unplug and replug the ground stations
4. Go through the GUI using the "Verify Setup" button to ensure that there is at least one ground station that communicate with each blimp
5. **Worst case:** update the blimp and ground station boards to give each blimp a unique name and each ground station a unique blimp name to look for

### Blimps receiving data slowly

You can usually tell that data is coming in slowly when a blimp has large oscillations and the motor only changes speed occasionally. This is typically due to the OptiTrack system not properly communicating with the PC that is receiving the data. Additionally, there could be some sort of clog in the serial communication to the ground stations.

1. Restart OptiTrack
2. Unplug and replug the ground stations
3. Plug in an ethernet cable to the TP-Link router and host laptop
3. **Worst case:** Fully restart and recalibrate OptiTrack, unplug and replug ground stations and blimps

### Not receiving OptiTrack data

1. Ensure you are connected to the same network as the OptiTrack PC
2. Ensure the host PC IP address and laptop IP address are correct in the TP-Link DHCP client list ([Section 5.2](https://www.tp-link.com/us/user-guides/tl-wr802n_v4/chapter-8-configure-the-router-in-client-mode#ug-sub-title-5))
3. Plug an ethernet cable into the laptop
4. **Worst case:** Restart network

### Blimps struggling to fly forward

Forward flight is difficult in this over-damped, under-actuated system. The best approach to fix this is to move the blimp chassis forward to be in front of the center of mass and naturally pitched slightly forward.

Also, any air conditioning draft will trap the blimps. In Upson 522, there is airflow from the middle of the OptiTrack area to the wall with the door that leads to the roof. Blimps will get stuck in the area between the unit and the wall.

## Setup

### Inflating Balloons

Inflate the helium balloon using the tank in Upson 566. The nozzle of the tank will slide under the inner plastic layer on the balloon inlet, and you should fill it until the balloon (with the battery on it) is around neutral buoyancy. Filling to above neutral buoyancy means you will need to go fishing every time you let go of the balloons, so I would not recommend that (foil balloons are also conductive and will take out a city block if they hit a power line).

### Attaching Markers

Markers can be made using the reflective tape around a silicon ball. They are easily attached using two-sided tape or simply making a loop out of one sided tape. It is better to make unique patterns as to not confuse OptiTrack and easily identify which blimp is which.


## Inconsistencies

- OptiTrack uses a different coordinate frame definition in that Z is not a vertical direction. Additionally, the value returned from OptiTrack is a quaternion instead of euler angles - this is all handled in the provided OptiTrack scripts but is good to understand for debugging purposes.