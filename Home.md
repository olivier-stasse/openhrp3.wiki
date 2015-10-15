OpenHRP-3
=========

topic/localization in this fork of OpenHRP-3 which allows to recompile CollisionDetector and provides localization of body during a simulation with the humanoid robot HRP-2. The point is here to keep the binary provided by Kawada. Because the dynamics simulator is created in the java plugin and calls the proprietary models of the HRP-2 actuators, we can not directly modify it. In addition there is no link to the instance of the dynamic simulator, and rewrite the dynamicsSimulator forbid to have a proper simulation of the compliance in the ankles. Therefore the CollisionDetector server which receives the body position has been modified. To get the position of the WAIST, please do the following.

1. Clone the repository with the branch topic/localization in a separate folder, typically $HOME/Downloads

    cd $HOME/Downloads

    git clone https://github.com/olivier-stasse/openhrp3.git

    cd openhrp3

2. Compile the repository

    mkdir build

    cd build

    cmake ..

    make

3. After verifying that openhrp-collision-detector has been compiled, make a copy in grx folder after backing up the one provided by grx:

    cd bin

    cp ./openhrp-collision-detector /opt/grx/bin/openhrp-collision-detector-hacked

    mv /opt/grx/bin/openhrp-collision-detector /opt/grx/bin/openhrp-collision-detector-backup

    ln -s /opt/grx/bin/openhrp-collision-detector-hacked /opt/grx/bin/openhrp-collision-detector

4. Compilation of the client 

    cd ../../server/CollisionDetector/test-client-localization/

    make

5. Start Eclipse, if you have already start it, close it to reload openhrp-collision-detector

6. Launch the simulation

7. Launch the test client:
     ./test-client

8. Launch the script to have the robot walking in a different terminal:
  
     cd /opt/grx/YOURROBOT/script


    ./sample.py

9. You should see the position and the orientation displayed in the terminal where test-client has been launched.
   
