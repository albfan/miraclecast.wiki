***NOTE***: This is from WIP source PR

Runs as a DBus activated systemd service to provides WiFi-Display source side functionalities
* Wait for peers appearing and check the role(s) they play (source and/or sink)
* Wait for RTSP connection request from sink after a P2P group formed
    * Exchange caps with sink
    * Establish WiFi-Display session
        * Finally, start [[gstencoder]] to stream your screen and audio
