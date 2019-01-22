AutoCompleteTextView is like combination of Spinner and EditText.           

Add This in your Layout....

           <AutoCompleteTextView
            android:id="@+id/auto_type"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_margin="@dimen/margin_10"
            android:background="@color/white"
            android:padding="@dimen/ten_view_size"
            android:maxLines="1"
            android:completionThreshold="1"
            android:singleLine="true" />

and use this code in your activity or fragment.

        String[] names = {"Sam", "Sushil", "Mahesh", "Lack"};
        final AutoCompleteTextView mType = view.findViewById(R.id.auto_type);
        ArrayAdapter<String> arrayAdapter = new ArrayAdapter<String>(activity, android.R.layout.simple_dropdown_item_1line, names);
        mType.setThreshold(1);
        mType.setAdapter(arrayAdapter);
        mType.setOnFocusChangeListener(new View.OnFocusChangeListener() {
            @Override
            public void onFocusChange(View v, boolean hasFocus) {
                mType.showDropDown();
            }
        });

           mType.addTextChangedListener(new TextWatcher() {
            @Override
            public void beforeTextChanged(CharSequence s, int start, int count, int after) {
            
            }
            
            @Override
            public void onTextChanged(CharSequence s, int start, int before, int count) {
                clearFocus();
                int position = Arrays.asList(names).indexOf(s);
                if(position>-1){
                    // your operation here
                }
            }
            
            @Override
            public void afterTextChanged(Editable s) {
            
            }
        });
