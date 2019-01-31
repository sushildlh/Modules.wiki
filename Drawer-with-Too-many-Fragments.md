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
            //You may not want to open the drawer on swipe from the left in this case
            mDrawer.setDrawerLockMode(DrawerLayout.LOCK_MODE_LOCKED_CLOSED);
            // Remove hamburger
            mToggle.setDrawerIndicatorEnabled(false);
            // Show back button
            getSupportActionBar().setDisplayHomeAsUpEnabled(true);
            // when DrawerToggle is disabled i.e. setDrawerIndicatorEnabled(false), navigation icon
            // clicks are disabled i.e. the UP button will not work.
            // We need to add a listener, as in below, so DrawerToggle will forward
            // click events to this listener.
    
            mToggle.setToolbarNavigationClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                    // Doesn't have to be onBackPressed
                    onBackPressed();
                }
            });
            
            
        } else {
            //You must regain the power of swipe for the drawer.
            mDrawer.setDrawerLockMode(DrawerLayout.LOCK_MODE_UNLOCKED);
            
            // Remove back button
            getSupportActionBar().setDisplayHomeAsUpEnabled(false);
            // Show hamburger
            mToggle.setDrawerIndicatorEnabled(true);
            // Remove the/any drawer toggle listener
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
