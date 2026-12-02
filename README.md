# IEEE-RAS-PROJECT-CYCLE-26-27
Smart Library Seat Availability System

A project to help students check how crowded different floors of the
library are before they go there.

The problem:

Students often have to walk through several floors of the library to
find an empty seat. This is especially inconvenient during busy hours.
At the moment, there is no simple way to check how many seats are
available on each floor before visiting.

Our idea

We plan to use cameras and an AI-based seat detection system to estimate
how many seats are occupied and how many are free.

The camera feed will be sent to a central processing unit. The system
will analyse the images, collect the results from different seating
areas, and show the estimated availability on a web or mobile dashboard.

How it works:

1.  Image capture - Cameras are placed so they can monitor the
    seating areas.
2.  Image processing - Images are sent to a central processing
    unit.
3. Seat detection - A computer-vision model identifies occupied
    and vacant seats.
4.  Data collection - Results from the different zones are
    combined.
5.  Dashboard update - The estimated availability for each floor is
    displayed for students.

 Dashboard

The dashboard is expected to show:

-   The estimated number of occupied seats.
-   The estimated number of vacant seats.
-   The approximate availability percentage for each floor.
-   An availability label: Good, Moderate, or Low.
-   When the information was last updated.

Example layout:

  Floor            Estimated availability Status
  -------------- ------------------------ ----------
  Ground Floor                        75% Good
  
  First Floor                         50% Moderate
  
  Second Floor                        20% Low
  

The figures above are only examples for the dashboard. They are not
results from a working system.

The displayed count will be an estimate. A seat may become occupied
after the latest update, so the system cannot guarantee that a
particular seat will be free when a student reaches the library.

Components being considered

Hardware

  Component                       Use
  ------------------------------- ------------------------------------------
  Camera module or USB camera     Capture images of seating areas
  Raspberry Pi or similar board   Process the captured images
  Central processing unit         Collect information from different zones
  Wi-Fi connection                Transfer data between devices
  Power supply                    Power the hardware

Software

  Technology        Use
  ----------------- ----------------------------------
  Python            Main programming language
  Computer vision   Detect occupied and vacant seats
  AI / ML model     Analyse camera images
  Web application   Show availability to students

The exact camera, processing board, AI model, and application framework
are yet to be finalised.

Processing approach

For the first version, we are considering a **centralised processing
unit** instead of putting a separate processor at every camera. This
should keep the prototype simpler and help control the cost.

We have also discussed using either a USB camera or an ESP32-CAM. The
choice will depend on the image quality needed, how many seats are being
monitored, and how reliably the camera can send data to the processing
unit.

Development plan

The first target is a small working prototype. We plan to:

1.  Set up a camera to capture a seating area.
2.  Test whether a computer-vision model can detect occupied and vacant
    seats.
3.  Run the detection on a central processing board.
4.  Add more seating zones and combine their results.
5.  Display the estimated availability on a basic web dashboard.
6.  Test the system in different lighting conditions and seating
    arrangements.

Where it could be used

-   College and university libraries
-   Cafeterias and food courts
-   Hospital waiting areas
-   Study halls and reading rooms

Notes

-   Availability will be updated periodically, not continuously.
-   Detection accuracy may be affected by lighting, camera angle,
    blocked views, and people moving around.
-   The system is intended to count seats, not identify people. Camera
    placement and handling of images should follow the library's privacy
    rules.

Project status

This is currently a project proposal and MVP plan. Component selection,
model development, and implementation are still in progress. More
details, code, circuit diagrams, and setup instructions will be added
here as the project develops.
