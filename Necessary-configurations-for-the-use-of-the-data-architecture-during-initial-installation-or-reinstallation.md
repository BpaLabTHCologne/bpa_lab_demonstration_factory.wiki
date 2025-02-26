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