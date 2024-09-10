

### Goal of the project: Identify the hard parts e.g. zip, and buttons in the textile, and move the robot arm to this position

- Robot: ViperX-250
- Link: https://docs.trossenrobotics.com/interbotix_xsarms_docs/specifications/wx250.html
- Object detection using YOLOv8: https://youtu.be/wuFCDEt2zIQ?si=SFqng1sdtB_er2Kv 

Work breakdown 

- Step 1: Take images of textiles, and label the hard parts e.g. zip, buttons ...

- Step 2: Train a ML model that detects, and segments them

- Step 3: Find the x,y coordinates (in image coordinate) of the identified parts

- Step 4: Translate the image coordinate to the world coordinate

- Step 5: Move the robot arm to this world coordinate

