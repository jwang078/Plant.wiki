Plant objects (see [code](https://github.com/himty/Plant/blob/master/java%20src/Plant.java)) stored in the `getFileDir()` directory of the phone. Each file holds one Plant object, and that one Plant object holds the information of one plant  entry (with a distinct `name` field) that the user entered in the EditPlantActivity. 

A Plant file is named `_plt_name_of_plant.txt` automatically (eg: `_plt_bob_the_builder.txt`). Everything is lowercase, consecutive spaces are removed, and spaces are replaced by underscores (`name.trim().replace(" ", "_").toLowerCase()` and `formatPlantName()`--see EditPlantActivity). The `_plt_` at the beginning of the file distinguishes Plant files from any other information that may be stored in that directory.

When accessing a file, first make sure the file exists:

    <insert code here> (untested-> File plantFile = new File(getFileDir()+"/_plt_plant_name.txt"); plantFile.exists();)

Then, open a ObjectInputStream and .readObject().

Code:

    try {
         FileInputStream fis = openFileInput("_plt_" + "name_of_plant" + ".txt");
         ObjectInputStream is = new ObjectInputStream(fis);
         Plant testplant = (Plant) is.readObject();
         is.close();
         fis.close();
         Log.i(TAG, testplant.species); //or any other characteristic in Plant class
     }
     catch (Exception e) {
         e.printStackTrace();
         Log.e(TAG, "Error: Cannot read from plant file");
     }