The purpose of this Wiki is to explain how the latitude and longitude of images captured through a DJI drone can be retrieved. Main pre-requisites:
* DJI drone (e.g. DJI Air 2S or DJI Mini 2)
* DJI drone account linked to the drone
* AirData (https://app.airdata.com/) account using the DJI credentials

## Downloading the Aerial Images and Flight Information from AirData

### Step 1: Capturing aerial images
* Capture aerial images using the DJI drone at a desired location.

_Tip: To ensure reliable latitude and longitude information, ensure that the GPS is connected to more than 5 satellited (minimum). The accuracy of the latitude and longitude improves with larger amounts of connected satellites._

_Tip: Ensure that the DJI drone is connected to a DJI account which is also subscribed on the AirData website. This will ensure that after the image collection campaign is completed, flight metadata (including latitude and longitude) can be retrieved online._

### Step 2: Downloading and categorizing aerial images
* After the image collection campaign is completed, an important step is to consolidate the images and its metadata. Important steps to follow:
1. Download all the captured images onto an HDD/SSD drive. The images can be downloaded either using the DJI app or by transferring manually the contents of the SD card.
1. Optional: categorize the images (e.g., by AGL or object of interest) and place them in different directories. 
1. Review all the images and keep only the ones useful for the project. Avoid keeping images which are very similar. Removing such images will save time during the annotation process.

### Step 3: Downloading flight logs from AirData (https://app.airdata.com/)
* Access the AirData website using the same login credentials as those used to operate the DJI drone. 
* On the top-right, click on **My Flights**.

![image](https://github.com/user-attachments/assets/6209dcca-8128-41e1-8e54-1e444c8c202e)

* Select **My Logs** from the header pane and then select **Flights**.

![image](https://github.com/user-attachments/assets/4c300214-45be-4201-9982-9402c7b6da7c)

* Select the flight of interest from the left-hand panel.

![image](https://github.com/user-attachments/assets/c14e042b-3f2c-44d2-b1be-02427dee5506)

* Once the flight of interest is selected, the flight details are displayed in the centre panel. 

![image](https://github.com/user-attachments/assets/09dec379-19e0-4e1a-84a1-2fec966ad380)

* The flight information can be downloaded in four different formats:
    * **KML (Keyhole Markup Language)**: A file format used to display geographic data in an Earth browser such as Google Earth. 
    * **GPS Exchange Format**: A text file with geographic information such as waypoints, tracks, and routes saved in it.
    * **CSV (Comma Separated Variables)**: A CSV file containing relevant flight data including flight time, latitude and longitude. 

