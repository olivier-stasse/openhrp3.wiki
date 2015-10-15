OpenHRP-3
=========

topic/localization in this fork of OpenHRP-3 which allows to recompile CollisionDetector and provides localization of body during a simulation with the humanoid robot HRP-2. The point is here to keep the binary provided by Kawada. Because the dynamics simulator is created in the java plugin and calls the proprietary models of the HRP-2 actuators, we can not directly modify it. In addition there is no link to the instance of the dynamic simulator, and rewrite the dynamicsSimulator forbid to have a proper simulation of the compliance in the ankles. Therefore the CollisionDetector server which receives the body position has been modified. To get the position of the WAIST, please do the following.

1. Clone the repository with the branch topic/localization in a separate folder, typically $HOME/Downloads
cd $HOME/Downloads
git clone 
