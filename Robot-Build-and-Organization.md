Build and Organization of Code

Our robot (written in Java) uses one of the preset builds provided by FIRST. We originally used Iterative Robot, but since it was deprecated, this was changed to Timed Robot. Code is organized by Commands and subsystems, each of which provide their own unique function to the robot. The file tree looks as follows:

Sandia Singularities Robot
     (Gradle Files)
     src
          main
               deploy
                    java
                         frc
                              robot
                                   commands
                                        command files
                                   subsystems
                                        subsystem files
                                   IO.java
                                   Main.java
                                   Robot.java

There you have it, the build for the robot code. (D**n Git editor not having tab ability- I had to press space more times than you want to know).