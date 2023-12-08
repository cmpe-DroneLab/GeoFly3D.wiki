 ### Glossary
* **GCP (Ground Control Point):** It is a known location used to help drones, satellites, and other devices make sure maps and photos are accurate by providing a reference point for positioning. 
* **Mission:** Job assigned to drones in the form of autonomously scanning regions and mapping them.
* **Mission Operations:**
    * **Pause Mission:** Temporarily suspending a current mission and storing the mission data for later potential use.
    * **Resume Mission:** Resuming a suspended mission by returning to the last position reached before suspension and proceeding with the previously planned route.


# Requirements
## 1 User Requirements
   * 1.1 Pre-Flight User Requirements
       * 1.1.1 Users shall be able to determine the area to be scanned from a third-party map.
       * 1.1.2 Users shall be able to determine the resolution of scanning.
       * 1.1.3 Users shall be able to see the estimated mission time.
       * 1.1.4 Users shall be able to register multiple different compatible drone models to the system.
       * 1.1.5 Users shall be able to register the number of spare batteries of the drone they enter.
       * 1.1.6 Users shall be able to see the estimated maximum flight time based on the current battery status and registered spare batteries.
       * 1.1.7 Users shall be able to have a planned route after selecting an area.
       * 1.1.8 Users shall be able to view previous missions.
       * 1.1.9 Users shall be able to select and resume a paused mission.
       * 1.1.10 Users shall be able to view drones' status (e.g. connection status).
       * 1.1.11 Users shall be able to save the mission and start any time later.

   * 1.2 Mid-Flight User Requirements
       * 1.2.1 Users shall be able to monitor real-time data from each drone, including location, battery status, and progress in the mission.
       * 1.2.2 Users shall be able to see the elapsed mission time and the estimated remaining time during a mission
       * 1.2.3 Users shall be able to pause a mission in progress.
       * 1.2.4 Users shall be able to receive notifications in case of unexpected events or technical issues.
       * 1.2.5 Users shall be able to view the routes and positions of the drones on the map.
       * 1.2.6 Users shall be able to access live footage provided by drone cameras.

   * 1.3 Post-Flight User Requirements
       * 1.3.1 Users shall be able to have access to all missions.
       * 1.3.2 Users shall be able to access and analyze the 3D terrain map generated from the collected images.
       * 1.3.3 Users shall be able to access raw images for further analysis.
       * 1.3.4 Users shall receive a mission report that includes mission duration, battery consumption, and anomalies encountered 
during the mission.
       * 1.3.5 Users shall be able to select a point from the map and see the drone camera image from that point.

## 2 System Requirements
   * 2.1 Pre-Flight System Requirements
       * 2.1.1 The system shall restrict the area selection based on the estimated operation times of drones.
       * 2.1.2 The system shall navigate the drones autonomously.
       * 2.1.3 The system shall optimize the route calculation to reduce battery consumption.
       * 2.1.4 The system shall integrate with GPS services to provide location information.
       * 2.1.5 The system shall take into consideration the resolution choice of the user during route calculation.
       * 2.1.6 The system should recommend the anticipated battery consumption needed, considering the pre-determined area.
       
   * 2.2 Mid-Flight System Requirements
       * 2.2.1 The system shall continuously track the real-time location and status of each drone.
       * 2.2.2 The system shall re-route/pause in case of unexpected events.
       * 2.2.3 The system shall have protocols to handle issues like connection loss with drones.

   * 2.3 Post-Flight System Requirements
       * 2.3.1 The system shall store the missions.
       * 2.3.2 The system shall generate and store a 3D terrain map from the collected images.
       * 2.3.3 The system shall provide an interface for users to access mission data, such as 3D maps, images, and flight logs.