Codalab provides you with a means of uploading data (and code) in a "private" repository, then reference such resources from your competitions.

When you are logged into Codalab, go to My Competitions>My Datasets>Create Dataset. Fill out the form:
[[images/my_datasets.png]]

You can upload different types of "data" (or code):
* **Public data:** Will be made visible for download.
* **Input data:** Will be made available to code submissions (but not be downloadable).
* **Reference data:** Will be made available to the scoring program (but not visible to participants nor to their code).
* **Ingestion program:** Organizer-provided code that will be run when code submissions are made.
* **Scoring program:** Organizer-provided code rating the predictions against the solutions.
* **Starting kit:** Organizer-provided kit, which may include sample code and sample submissions.

Upload the your file `DataName.zip`. After you upload, you should see your new dataset in the data table. The KEY can be used to refer to it from the YAML file, e.g.
```input_data: dac49905-dda0-4857-922a-02ca957ec8fd
public_data: dac49905-dda0-4857-922a-02ca957ec8fd
```
   
You can also use the editor. In Competitions I’m running, find your competition and click “Edit”:
[[images/edit_challenge.png]]

Find the menus for Input Data, Reference Data, Public Data, Ingestion Program, Scoring Program, and Starting Kit. Select the right dataset, as don’t forget to SAVE YOUR CHANGES.
 
