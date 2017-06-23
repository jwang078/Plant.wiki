Plant objects (see [code](https://github.com/himty/Plant/blob/master/java%20src/Plant.java)) are stored in the `getFilesDir()` directory of the phone. Each file holds one Plant object, and that one Plant object holds the information of one plant  entry (with a distinct `name` field) that the user entered in the EditPlantActivity. 

A Plant file is named `_plt_name_of_plant.txt` automatically (eg: `_plt_bob_the_builder.txt`). Everything is lowercase, consecutive spaces are removed, and spaces are replaced by underscores (`name.trim().replace(" ", "_").toLowerCase()` and `formatPlantName()`--see EditPlantActivity). The `_plt_` at the beginning of the file distinguishes Plant files from any other information that may be stored in that directory.

Note that these files still exist after reinstalling the apk when debugging (and possibly still exist after the user uninstalls the app--a problem :/);

# Accessing Files

## 1a. If you know the plant's name already

Make sure the file exists:

    if((new File(getFilesDir()+"/_plt_plant_name.txt")).exists()) {
        //do 2nd step below
    }

## 1b. If you want to find all Plant files

Search through the `getFilesDir()` directory and save all Plant names:

    ArrayList<String> plantList = new ArrayList();
    File[] list = getFilesDir().listFiles();
    if(list!=null)
        for (File fil : list) {
            if (fil.getName().substring(0,5).equals("_plt_")) {
                plantList.add(fil.getName());
            }
        }

## 2. Read object data from the file

Open a ObjectInputStream and .readObject():

    try {
         FileInputStream fis = openFileInput("_plt_" + "name_of_plant" + ".txt");
         ObjectInputStream is = new ObjectInputStream(fis);
         Plant testplant = (Plant) is.readObject(); //HOORAY!!!
         is.close();
         fis.close();
     }
     catch (Exception e) {
         e.printStackTrace();
         Log.e(TAG, "Error: Cannot read from plant file");
     }
    
    Log.i(TAG, testplant.species); //or any other characteristic in Plant class

## 3. Delete a file

If you have a File object:

    plantFile.delete();

If you have a plant name:

    new File(getFilesDir()+"/"+plantFileName).delete();