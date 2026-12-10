CAR PLATE AI — LICENSE PLATE DETECTION & RECOGNITION SYSTEM

=========================================================



A computer vision and AI pipeline for detecting vehicle license plates and recognizing characters using CiRA CORE, custom-trained YOLO object detection models, and Python scripting.





KEY FEATURES

------------

- Two-Stage Detection & OCR Pipeline:

  1. License Plate Detection (`lincese-AI/`): Detects and localizes vehicle license plates from input images using a custom YOLO model (`test.cfg`, `train.weights`, `obj.names`).

  2. Character Recognition (`alphabes-AI/`): Recognizes individual characters/digits on the detected plate using a dedicated character detection model (`test.cfg`, `train.weights`, `obj.names`).

- CiRA CORE Integration (`AI/car_plateAI.npj`): Visual AI workflow project configured in CiRA CORE for end-to-end inference and testing.

- Python Automation & Post-Processing (`cira_license.py`): Python script for handling detection outputs, formatting recognized plate text, or integrating with external logic.

- Custom Training Datasets (`dataset1/`, `license_plate/`): Annotated vehicle and cropped license plate image datasets with ground-truth label files (`lincese_data.gt`, `alphabes.gt`, `AI2.gt`).





PROJECT STRUCTURE

-----------------

- car_plateAI/

  - cira_license.py         Python script for license plate processing / CiRA integration

  - AI/

    - car_plateAI.npj       CiRA CORE project file

  - lincese-AI/

    - test.cfg              YOLO network configuration for license plate detection

    - train.weights         Trained model weights for license plate detection

    - obj.names             Class labels for plate detection

  - alphabes-AI/

    - test.cfg              YOLO network configuration for character recognition

    - train.weights         Trained model weights for plate characters

    - obj.names             Character class labels

  - dataset1/               Annotated vehicle image dataset and ground-truth files

  - license_plate/          Cropped license plate dataset and ground-truth annotations

- p/                        Sample test images and result screenshots





GETTING STARTED

---------------

1. Prerequisites:

   - CiRA CORE installed (to open and run `car_plateAI/AI/car_plateAI.npj`)

   - Python 3.x (to run or customize `car_plateAI/cira_license.py`)



2. Running the Workflow:

   - Open `car_plateAI/AI/car_plateAI.npj` in CiRA CORE.

   - Verify the model paths pointing to `lincese-AI/` and `alphabes-AI/` (`test.cfg`, `train.weights`, and `obj.names`).

   - Run inference on test images or a live camera feed, and execute `cira_license.py` as needed for output handling.





NOTES

-----

- Built as an Artificial Intelligence & Computer Vision project.

- Note: GitHub has a 100 MB per-file limit (`train.weights` files here are ~23 MB each, so they can be uploaded directly without Git LFS).

- Consider removing system cache files (`Thumbs.db`, `.DS_Store`) and temporary screenshots (`p/`) if you want a cleaner repository structure.
