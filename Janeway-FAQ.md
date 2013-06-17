* [How do I change the look and feel of Janeway?](#q1)
* [How do I control what modules the Janeway client has installed?](#q2)

### <a id='q1'></a>How do I change the look and feel of Janeway?
  Edit the main method in `edu.wpi.cs.wpisuitetng.janeway.JanewayGUILauncher` where the `UIManager.setLookAndFeel` method is called. If this line is commented out, the default system look and feel will be used. Other options can be [found here](http://docs.oracle.com/javase/tutorial/uiswing/lookandfeel/plaf.html#available) We are currently using the cross platform look and feel to make testing and development easier. The cross platform look and feel ensures the GUI looks mostly the same on all platforms.

### <a id='q2'></a>How do I control what modules the Janeway client has installed?
  You can edit the `modules.conf` file in the Janeway project folder. This file specifies where Janeway will look for module JAR files and which module classes will be loaded.