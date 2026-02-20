# Data architecture

# IMPORTANT: Data architecture is as of today (20.02.2026) not included in the new release. Please refer to Camunda8.3 branch for the time beeing.

![Datenarchitektur_Prototyp](https://github.com/user-attachments/assets/2b7fe39d-5af7-43a4-8a10-88758ba045f6)

## Overview of the available data

![data_overview](https://github.com/user-attachments/assets/007499ff-b8c6-4595-8563-6d3e2ef096df)

The FT factory sends mutiple messages with different topics via the message broker. Examplary logs of the "manufacturing scenario" and the "stock in" scenario are available here: [sample data](https://github.com/BpaLabTHCologne/bpa_lab_docs/tree/main/Sample_data)  

Currently a subset of topics are subscribed by filebeat (refer to filebeat/filebeat.yml) and stored in elasticsearch:
*  "bpalab/ftfactory/i/bme680"
*  "bpalab/ftfactory/i/ldr"
*  "bpalab/ftfactory/f/i/order"
*  "bpalab/ftfactory/f/i/state/hbw"
*  "bpalab/ftfactory/f/i/state/vgr"
*  "bpalab/ftfactory/f/i/state/mpo"
*  "bpalab/ftfactory/f/i/state/sld" 

# How to use Grafana?

> :information_source: The following explanation assumes that the necessary configurations were carried out when the system was first installed or reinstalled; if not, this must be done later. See the following Wiki entry: https://github.com/BpaLabTHCologne/bpa_lab_demonstration_factory/wiki/Necessary-configurations-for-the-use-of-the-data-architecture-during-initial-installation-or-reinstallation

1. Once the Docker containers have been started and booted, Grafana can be accessed as a service via http://localhost:3008/.

2. A login screen now appears in which the username **admin** and the password **admin** must be entered.

3. The next step is to update your password, but this should simply be skipped using the **Skip** button.

![Skip_Grafana](https://github.com/user-attachments/assets/b3b73565-d223-4e63-99e3-a5c0fef0eced)

4. The “Dashboards” area can be opened via the side menu. The various dashboards should already be available there. Click on the dashboard to display it.

![Menübereich_Dashboard_Grafana](https://github.com/user-attachments/assets/08bd9437-4442-4513-ab6a-30f5c4451630)
