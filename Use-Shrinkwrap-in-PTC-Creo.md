### Prerequisites
- PTC-Creo has to be installed on your laptop;
- All the libraries containing 3D assemblies and parts of iRonCub have to be downloaded in a local folder.

Please refer to [this issue](https://github.com/dic-iit/element_automatic-cad-cfd/issues/4) and to all the issues which are linked inside for correctly managing the two requirements pointed above.

### Procedure

1. If you have correctly done the previous steps, PTC-Creo starting page should look like the one in the picture below. 
![00 Schermata_Iniziale](https://user-images.githubusercontent.com/76959927/105153218-77a37880-5b08-11eb-881a-68196597fd64.PNG)

2. Click on *__Open__* and a navigation window will appear. Go into your local copy of **element_ironcub-design/cad** folder and open *ironcub_aaa.asm* file (this operation can take a few minutes to complete).
![01 Selezione_Modello_Didascalie](https://user-images.githubusercontent.com/76959927/105155007-678c9880-5b0a-11eb-8022-c238a48e3c88.PNG)

3. Once iRonCub model is loaded (it can be possible to see some errors/warnings because of some small components like screws which have not been loaded), you can go in *__View__* tab, select *__Manage View &#8594; View Manager__* and then select a *Simplified Representation* double-clicking on it (please refer to https://github.com/dic-iit/element_automatic-cad-cfd/issues/8 for creating your own Simplified Representation).
![02 Selezione_Simplified_Representation](https://user-images.githubusercontent.com/76959927/105156845-a7547f80-5b0c-11eb-8a2c-b64a543931d7.PNG)

4. Now, acording to the rules of the chosen Simplified Representation, you should see a limited number of iRonCub components. If you want to create a **Shrinkwrap**, you have to go in *__File &#8594; Save As &#8594; Save a Copy__*.
![03 Schermata_Pre-Salvataggio](https://user-images.githubusercontent.com/76959927/105159921-ee903f80-5b0f-11eb-8a21-e64569d9dea3.PNG)
A new window will appear, select **Shrinkwrap** in *__Type__* and choose a *Name* for the new part. Click **Ok**.
![04 Salvataggio_Shrinkwrap](https://user-images.githubusercontent.com/76959927/105161371-99edc400-5b11-11eb-9b87-b8dd64a4f58f.PNG)

5. The window shown in the image below will open, allowing the user to set how to get the shrinkwrap of the model. Please refer to [Types_of_Shrinkwrap](http://support.ptc.com/help/creo/creo_optm/italian/index.html#page/optm%2Foptions_modeler%2Fasm_three_sub%2FTypes_of_Shrinkwrap_Models.html%23wwconnect_header) for a complete explanation of each type of Shrinkwrap that can be generated.
![05 Tipi_di_Shrinkwrap](https://user-images.githubusercontent.com/76959927/105162277-ade5f580-5b12-11eb-9542-696f2c298640.PNG)

### Examples

1. *__Creation Method__*: *Surface Subset*
*__Level Quality__* = *1* (the lowest)
![06 Esempio_01](https://user-images.githubusercontent.com/76959927/105163532-547ec600-5b14-11eb-82c7-995ca49187f8.PNG)

2. *__Creation Method__*: *Surface Subset*
*__Level Quality__* = *5* (medium)
![06 Esempio_02](https://user-images.githubusercontent.com/76959927/105164009-e1c21a80-5b14-11eb-9053-3cfb80ed4d21.PNG)

3. *__Creation Method__*: *Faceted Solid*
*__Level Quality__* = *10* (the highest)
![06 Esempio_03](https://user-images.githubusercontent.com/76959927/105164422-6745ca80-5b15-11eb-959a-672cee94e323.PNG)

4. *__Creation Method__*: *Merged Solid*
*__Level Quality__* = *5*
![06 Esempio_04](https://user-images.githubusercontent.com/76959927/105164438-6d3bab80-5b15-11eb-8561-978914f5baac.PNG)

5. *__Creation Method__*: *Merged Solid*
*__Level Quality__* = *5* (adding manually internal components)
![06 Esempio_05](https://user-images.githubusercontent.com/76959927/105164702-bb50af00-5b15-11eb-87ee-5a9ea7ac9244.PNG)