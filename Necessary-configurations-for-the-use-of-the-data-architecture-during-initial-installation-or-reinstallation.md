# Introductory explanation

The following configurations and steps must be carried out **once** for the data architecture to function correctly if ...

* The system that is first installed and executed on a computer.

* The volumes of the system in Docker are deleted. If Docker has to be completely reinstalled, this has the same effect. Only deleting the images and reinstalling them does not have the same effect and this configuration does not have to be carried out again!

# Configurations in Elasticsearch via Kibana

These configurations are necessary so that the timestamp data fields of the event data recorded by Camunda can be mapped correctly into the virtual tables via Trino.

1. After starting the system via Docker Compose (see README), Kibana can be accessed via http://localhost:5601 after some time.

2. As soon as you have opened Kibana, you must enter **Index Management** in the search and click on it (see the following image).

![Index_Management_eingeben](https://github.com/user-attachments/assets/a5c50bc5-502f-47c7-8ad5-42650f8fdb5f)

3. Then click on the **Index Templates** tab (see the following image).

![Index_Templates_klicken](https://github.com/user-attachments/assets/e9a436a5-f972-4105-b1d9-448dcfbe7d83)

4. Then enter **operate-flownode** in the search and click on the corresponding index template (see the following image).

![operate-flownode_eingeben](https://github.com/user-attachments/assets/09c669df-3338-44f9-8937-d57af10bb6f8)

5. A side window will open. Here you must first click on **Manage** and then on **Edit** (see the following image).

![4_Index_template_anklicken_und_edititeren](https://github.com/user-attachments/assets/99a20b53-ca05-42e3-8362-ce8dfde30ac1)

6. Then you have to click on **Mappings** (see the following image).

![5_Mappings_anklicken](https://github.com/user-attachments/assets/0d4567ed-542a-428c-a2aa-07e914ba77ee)

7. Then enter **date** in the search and edit the **endDate** field (see the following image).

![6_date_suchen_und_beide_Datumsfelder_editieren](https://github.com/user-attachments/assets/3d56d827-2273-48af-8f7c-326c37783cac)

8. A side window will open. Here you must deactivate **Set format** and then click on **Update** (see the following image).

![8_Set_Format_ausschalten_und_update_drücken](https://github.com/user-attachments/assets/5a503d27-2f21-42e7-a061-e3bb709c2117)

9. You must also repeat the last step for the **startDate** field.

10. After you have made the adjustments for the **endDate** and **startDate** fields, you must click on **Review template** and then on **Save template** to apply the changes to the template (see the following image).

![9_Review_Template_anklicken_und_save_template_drücken](https://github.com/user-attachments/assets/0e19e852-159a-4316-9bd2-b4b941a3c479)

11. After customizing the index template, the index itself must now be deleted again so that a new index is automatically created based on the customized template during operation. To do this, click on the **Indexes** tab, then search for **operate-flownode** and click on it.

![10_Zurück_zu_indices _und_operate-flownode_suchen](https://github.com/user-attachments/assets/0df97de7-3963-4d83-9079-bf3647a309e2)

12. A side window will open again. In this window, you must first click on **Manage** and then on **Delete index** (see the following image).

![Lösche_den_index](https://github.com/user-attachments/assets/57f20a1c-9f95-4764-8411-ed9d0d08d4bb)

This completes the necessary configurations for Elasticsearch and you can close Kibana again.


# Configurations in Grafana

Following the configuration of Elasticsearch, the remaining configurations can be carried out in Grafana. So that the existing dashboards can be used.

1. Access the Grafana service via http://localhost:3008/.

2. A login screen now appears in which the username **admin** and the password **admin** must be entered.

3. The next step is to update your password, but this should simply be skipped using the Skip button (see the following image).

![Skip_Grafana](https://github.com/user-attachments/assets/3966fb50-76d6-4d2f-b009-190265124ba4)

4. You are now in the home screen. Here you can open a side menu in the left-hand corner. There you have to click on **Connections** and then on **Add new connection** (see the following image).

![Neue_Verbindung_hinzufügen](https://github.com/user-attachments/assets/76b076b4-3909-4c4b-9749-2f4ef149359f)

5. Then search for **Trino** in the search bar and click on it (see the following image).

![Trino_Verbindung](https://github.com/user-attachments/assets/2ef6982c-a9c6-482a-9d9e-ef155c8b160b)

6. You can then click on **Install** in the right-hand corner.

7. After the installation you can open the side menu again and click on **Data sources** via **Connections** (see the following image).

![Datenquellen_anzeigen](https://github.com/user-attachments/assets/7a07a08e-0d0b-4139-af63-417f09b4a2de)

8. Then click on **Add new data source** in the top right-hand corner.

9. Search for **Trino** and click on it (see the following image).

![Trino_Datenquelle_hinzufügen](https://github.com/user-attachments/assets/915ba0dd-1b79-43d2-ac6d-5032756ef600)

10. Then you can configure Trino as a data source. Here you just have to enter `http://trino:8080` under **URL**. Then click on **Save & test** (see the following image). The connection should have been successfully established.

![Trino_Datenquelle_konfigurieren](https://github.com/user-attachments/assets/4e2874ed-100d-4d1c-8caa-96ef8c1c8b9a)

11. Now you can click on **Dashboards** in the side menu (see the following image).

![Dashboards](https://github.com/user-attachments/assets/05aad94d-e54f-4339-a3a8-c5cd74be434c)

12. Dann musst du unter **New** auf **Import** klicken (see the following image).

![Import_Dashboard](https://github.com/user-attachments/assets/dbda6fe8-6c26-40d9-9e2d-3eb961838575)

13. Import one of the dashboards located in your locally cloned project **bpa_lab_demonstration_factory** in the **grafana_dashboards** folder. The dashboards must be imported individually.

14. When you open one of the dashboards, nothing will be displayed at first and an error icon will be displayed in the left corner of each element of the dashboard. To fix this you have to go into edit mode and hold the mouse pointer over an element. Then you will see a **menu option (three dots)** that you need to click on. Then click on **Edit** (see the following image as example).

![Editieren_von_Element](https://github.com/user-attachments/assets/ab29bcb9-f5dd-4475-9bac-74410214a96b)

15. Click on **Refresh** (see the following image). and the error symbol in the left corner should disappear. As mentioned, each element of each of the dashboards must be refreshed once in this way for them to work.

![Refreshen_Element](https://github.com/user-attachments/assets/dafd26e9-83da-4b8e-a1ce-2b1eeb20e557)

This completes all the necessary configurations so that the data architecture and dashboards can function correctly.
