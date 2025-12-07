Beaverlib includes a class that can be used as a vision subsystem.

***
# Using Apriltag Pipeline
1. To do this, first follow [Photon Vision's](https://docs.photonvision.org/en/latest/docs/quick-start/quick-install.html) docs and make sure you are able to detect 3d apriltags.
2. Then, make a new file in your subsystems folder (Or wherever you keep your subsystems), named Vision
3.  Set `val Vision = BeaverPhotonVision()`
  - This will create a new subsystem named Vision. Every periodic, it will check each of the cameras for new results, and will call listener.update for each new result.
4. Create a new BeaverVisionCamera for each of you connected Photon Vision cameras 
  4.1. Set the name of the BeaverVisionCamera to what it is on the PhotonVision Dashboard



