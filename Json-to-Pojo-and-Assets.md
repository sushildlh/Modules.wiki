put this into gradle `implementation 'com.squareup.retrofit2:converter-gson:2.4.0'`

Use below code for reading from assets file and convert 

 

    public List<ResultObject> getAllData(Context context) {
            String json = loadJSONFromAsset(context);
            Gson gson = new GsonBuilder().create();
            Type founderListType = new TypeToken<ArrayList<ResultObject>>(){}.getType();
            List<ResultObject> resultObjects = gson.fromJson(json,founderListType);
            return resultObjects;
        }
    
        private String loadJSONFromAsset(Context context) {
            String json = null;
            try {
                InputStream is = context.getAssets().open("sample.json");
                int size = is.available();
                byte[] buffer = new byte[size];
                is.read(buffer);
                is.close();
                json = new String(buffer, "UTF-8");
            } catch (IOException ex) {
                ex.printStackTrace();
                return null;
            }
            return json;
        }

For more details go through these links

[Gson — Mapping of Arrays and Lists of Objects][1]

[GSON to Fetch/Parse JSON in Android][2]


  [1]: https://futurestud.io/tutorials/gson-mapping-of-arrays-and-lists-of-objects
  [2]: http://technicaljungle.com/gson-library-to-fetch-parse-json-java-models-android/