Here all initialization of View and Drawer and Toggle.

        mDrawer = (DrawerLayout) findViewById(R.id.drawer);
        mToggle = new ActionBarDrawerToggle(
                this, mDrawer, mToolbar, "Open navigation drawer", "Close navigation drawer");
        mDrawer.addDrawerListener(mToggle);
        mToggle.syncState();
    
        mNavigation = (NavigationView) findViewById(R.id.navigation_view);
        mNavigation.setNavigationItemSelectedListener(this);
        mNavigation.setItemIconTintList(null);
        getSupportFragmentManager().beginTransaction().replace(R.id.top_layout, new HomeFragment()).commit();
    
        setFontToNavigation(mNavigation);
        setUserData();
        mNavigation.getHeaderView(0).findViewById(R.id.navigation_header).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                isHome(true);
                mDrawer.closeDrawer(GravityCompat.START);
            }
        });
 

isHome() method ...

    public void isHome(boolean isValue) {
        
        if (isValue) {
           
            mDrawer.setDrawerLockMode(DrawerLayout.LOCK_MODE_LOCKED_CLOSED);
           
            mToggle.setDrawerIndicatorEnabled(false);
           
            getSupportActionBar().setDisplayHomeAsUpEnabled(true);
           
    
            mToggle.setToolbarNavigationClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                    onBackPressed();
                }
            });
            
            
        } else {
          
            mDrawer.setDrawerLockMode(DrawerLayout.LOCK_MODE_UNLOCKED);
            
          
            getSupportActionBar().setDisplayHomeAsUpEnabled(false);
           
            mToggle.setDrawerIndicatorEnabled(true);
           
            mToggle.setToolbarNavigationClickListener(null);
        }
    }

onBackPressed() method ....

    @Override
    public void onBackPressed() {
        if (mDrawer.isDrawerOpen(GravityCompat.START)) {
            mDrawer.closeDrawer(GravityCompat.START);
        } else {
                super.onBackPressed();
        }

    }


Always use `addToBackStack(null)` or `addToBackStack("Your can pass any string here")` in the fragment transaction

For setting Drawer header part.

((TextView) mNavigation.getHeaderView(0).findViewById(R.id.name)).setText("Your text to be shown")
