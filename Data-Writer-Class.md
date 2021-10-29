# Deprecated
The Data Writer enables the GPS-Direction-Logic to send the direction to the client.

When creating a instance, a reader function needs to be given which supplies the reader with data. This function needs to be thread save because the writing function is executed in a different thread to keep the system responsive.