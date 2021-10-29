# Deprecated
The Data Reader Class enables the a GPS_Direction_Logic to read positional Data from the Client (The Drone).

 For the Initaialisation a read function needs to be defined that supplies the position to the GPS_Direction_Logic.

THis action should be Thread save because the reading process is started in a seperate thread to keep the System responsive