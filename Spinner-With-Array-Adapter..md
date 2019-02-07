Bind your Spinner and use this code ..
 
        MyObject data = new CityAndLocality("0", "Select From Options");
        ArrayList<MyObject> arrayList = new ArrayList<>();
        arrayList.add(data);
        arrayList.addAll(allDatas);
        MyAdapter mAdapter = new MyAdapter(context, R.layout.spinner, arrayList);
        mSpinner.setAdapter(mAdapter);

spinner.xml

    <?xml version="1.0" encoding="utf-8"?>
    <TextView xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/name"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="@dimen/margin_10"
    android:textColor="@color/black"
    android:text="" />

MyAdapter code here

    public class MyAdapter  extends ArrayAdapter<MyObject> {
    
    private LayoutInflater mInflater;
    private ArrayList<MyObject> datas;
    
    public MyAdapter (@NonNull Context context, int resource, @NonNull ArrayList<MyObject> datas) {
        super(context, resource,datas);
        mInflater = LayoutInflater.from(context);
        this.datas = datas;
    }
    
    
    @Override
    public View getDropDownView(int position, @Nullable View convertView, @NonNull ViewGroup parent) {
        if (convertView == null) {
            convertView = mInflater.inflate(R.layout.spinner, parent, false);
        }
        
        TextView textView = convertView.findViewById(R.id.text);
        textView.setText(datas.get(position).getName());
        textView.setTag(datas.get(position).getId());
        return convertView;
    }
    
    }

MyObject.class here ....

    class MyObject{
    private String id;
    private String name;
    public String getName(){ return name;}
    public String getId(){return id;} 
    @Override
    public String toString() {
        return name;
    }
    }

OnItemSelectedListener for spinner

            mSpinner.setOnItemSelectedListener(new AdapterView.OnItemSelectedListener() {
            @Override
            public void onItemSelected(AdapterView<?> parent, View view, int position, long id) {
                Toast.makeText(parent.getContext(), "Id " +
                        ((TextView)view).getTag() + " Name : "+  ((TextView)view).getText() , Toast.LENGTH_LONG).show();
            }
    
            @Override
            public void onNothingSelected(AdapterView<?> parent) {
        
            }
            });