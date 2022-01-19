# How to use HaccTheHub

After starting the system and open up the WebGUI as described in the README.md file, look at the lesson that you're interested in. In this example we'll be using `Learn nmap Basics`. Under the lesson name, besides the description, objective and prerequisites of the lesson, you can see a list of boxes required for the lesson.

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/requried_boxes.png)

To see these boxes, you can click on the `Box` tab on the sidebar. Before doing that though, you should start the network on which all of the boxes will lives which is very **important** to do.

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/enable_network.png)

On the `Box` tab, we have a list of predefined boxes with `vlos` already pulled and ready to be started while `nmap_target` isn't.

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/status.png)

To download `nmap_target`, we can click on the download button at the bottom of the box and wait for it to be pulled from Docker Hub.

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/pull.png)
![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/pulling.png)

When that is done, we can finally start up the two required boxes by clicking on the play buttons beneath them.

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/start.png)

We can see that the status of these two boxes changed from `pulled` to `running`

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/running.png)

To enter the lesson, click on `Lesson` on the sidebar then click on the Lesson name

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/enter_lesson.png)

Since we're using a self-signed certificate for the noVNC WebGUI and browsers aren't exactly fond of allowing those to be rendered in iframes, you would need to take some extra steps in order to get the VNC working properly.

Right-click on the region of the error then This Frame > Open Frame in New Tab.

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/open_frame.png)

A new tab will be opened and you can click on Advanced > Accept the Risk and Continue to accept the self-signed certificate

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/accept_risk.png)

Close the new tab and refresh the playground page. VNC should now be working correctly.

After clicking on Connect

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/connect.png)

And then fill in `HaccZeHub` as the password.

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/password.png)

Voilà, you're now ready to learn cybersecurity. Happy learning!

![](https://raw.githubusercontent.com/J4FSec/HaccTheHub/main/images/vnc.png)