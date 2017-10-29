Codalab provides you with a means of uploading data (and code) in a "private" repository, then reference such resources from your competitions.

When you are logged into Codalab, go to My Competitions>My Datasets>Create Dataset. Fill out the form:
[[images/my_datasets.png]]
 
Upload the file DataName_input_data.zip. After you upload, you should see your dataset in the data table. The KEY can be used to refer to it from the YAML file, both for public_data and input_data.
input_data: dac49905-dda0-4857-922a-02ca957ec8fd
public_data: dac49905-dda0-4857-922a-02ca957ec8fd
   
Do the same thing for DataName_reference_data.zip. IMPORTANT, use the correct data Type (input_data or reference_data) in the form when you create the dataset. You can then use the key obtained in the YAML file:
reference_data: 0d8c9c0e-7609-4314-bf1c-3154cdee3462
You need only to specify public_data in phase 1. Use the same input_data and reference_data keys in both phases.
You can also use the editor. In Competitions I’m running, find your competition and click “Edit”:
 
Find the menus for Input Data, Reference Data, and Public Data. Select the right dataset, as don’t forget to SAVE YOUR CHANGES.
 
