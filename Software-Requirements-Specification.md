 ### Glossary
* **GCP (Ground Control Point):** It is a known location used to help drones, satellites, and other devices to make sure maps and photos are accurate by providing a reference point for positioning. 
# Requirements
## 1. Functional Requirements

### 1.1 User Requirements
   * 1.1.1 Pre-Flight User Requirements
       * 1.1.1.1 Users shall be able to determine the area to be scanned from third party map.
       * 1.1.1.2 Users shall be able to determine resolution of scanning.
       * 1.1.1.2.b Users shall be able to see estimated scanning time.
       * 1.1.1.3 Users shall be able to register multiple different compatible drone models to the system.
       * 1.1.1.4 Users shall be able to register the number of spare batteries of the drone they enter.
       * 1.1.1.5 Users shall be able to have planned route after selecting area.
       * 1.1.1.6 Users shall be able to view and select from paused flights.
       
       
   * 1.1.2 Mid-Flight User Requirements
       * 1.1.2.1 Users shall be able to monitor real-time data from each drone, including location, battery status, and progress in the mission.
       * ?1.1.2.2 Users shall be able to pause, resume, or cancel a mission in progress.
       * 1.1.2.3 Users shall receive notifications in case of unexpected events, like weather changes or technical issues.
       * 1.1.2.4 Users shall be able to view the routes and positions of the drones in the map.

   * 1.1.3 Post-Flight User Requirements
       * 1.1.3.1 Users shall be able to have access to all flown routes.
       * 1.1.3.2 Users shall be able to access and analyze the 3D terrain map generated from the collected images.
       * 1.1.3.3 Users shall be able to access raw images for further analysis.
       * 1.1.3.4 Users shall receive a mission report that includes mission duration, battery consumption, and any anomalies encountered 
during the mission.
       * 1.1.3.5 Users shall be able to select point from map and see drone camera image from that point.
       
### 1.2 System Requirements
   * 1.2.1 Pre-Flight System Requirements
       * 1.2.1.1 The system/platform shall restrict the area selection based on the estimated operation times of drones.
       * 1.2.1.2 The system/platform shall navigate the drones autonomously.
       * 1.2.1.3 The system/platform shall optimize the route calculation to reduce battery consumption.
       * 1.2.1.4 The system/platform shall provide a user-friendly interface for area selection.
       * ?1.2.1.5 The system/platform shall integrate with GPS services to provide accurate location information.
       * ?1.2.1.6 The system/platform shall perform pre-flight safety checks such as assessing weather conditions, and drone health/battery status.
       * 1.2.1.7 The system/platform shall take into consideration of resolution choice of user during route calculation
       
   * 1.2.2 Mid-Flight System Requirements
       * 1.2.2.1 The system/platform shall continuously track the real-time location and status of each drone.
       * ?1.2.2.2 The system/platform shall re-route/cancel in case of obstacles or changing weather conditions.
       * 1.2.2.3 The system/platform shall have protocols like connection loss with drone.
       * 1.2.2.4 The system/platform shall ensure that the drones automatically return to replace the battery and continue where they left off.
   * 1.2.3 Post-Flight System Requirements
       * 1.2.3.1 The system/platform shall save all flown routes.
       * 1.2.3.2 The system/platform shall generate and store a 3D terrain map from the collected images in geotiff format.
       * ?1.2.3.3 The system/platform shall provide a user-friendly interface for users to access mission data, such as 3D maps, images, and flight logs.
       * ???1.2.3.4 The system/platform shall perform automatic data backup to prevent data loss.



