    @SuppressLint("RestrictedApi")
    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        menu.clear();
        getMenuInflater().inflate(R.menu.all_page_menu, menu);
        if(menu instanceof MenuBuilder) {  
            MenuBuilder m = (MenuBuilder) menu;
            m.setOptionalIconsVisible(true);
        }
        return true;
    }


From this [Link](https://stackoverflow.com/a/42253596/5305430).