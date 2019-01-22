Set your font on menu in `onCreateOptionsMenu` and also change its font.

    @Override
      public void onCreateOptionsMenu(Menu menu, MenuInflater inflater) {
        super.onCreateOptionsMenu(menu, inflater);
        inflater.inflate(R.menu.menu_add_pet, menu);
        setFontMenu(activity, menu);
      }


       public static void setFontMenu(Context context, Menu menu) {
        for (int i = 0; i < menu.size(); i++) {
            MenuItem mi = menu.getItem(i);
            //for aapplying a font to subMenu ...
            SubMenu subMenu = mi.getSubMenu();
            if (subMenu != null && subMenu.size() > 0) {
                for (int j = 0; j < subMenu.size(); j++) {
                    MenuItem subMenuItem = subMenu.getItem(j);
                    applyFontToMenuItem(context, subMenuItem);
                }
            }
            //the method we have create in activity
            applyFontToMenuItem(context, mi);
        }
    }
    
    
    public static void applyFontToMenuItem(Context context, MenuItem mi) {
        Typeface font = Typeface.createFromAsset(context.getAssets(), "your_font_name.ttf");
        SpannableString mNewTitle = new SpannableString(mi.getTitle());
        mNewTitle.setSpan(new CustomTypefaceSpan("", font), 0, mNewTitle.length(), Spannable.SPAN_INCLUSIVE_INCLUSIVE);
        mi.setTitle(mNewTitle);
    }

Set your font on Toolbar text.

add `<item name="android:textViewStyle">@style/Sam</item>` in your activity style xml like below and add font in font folder in res...


      <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
        <item name="android:textViewStyle">@style/Sam</item>
       </style>

  

     <style name="Sam" parent="android:Widget.TextView">
        <item name="android:fontFamily">@font/your_font_name</item>
     </style>

