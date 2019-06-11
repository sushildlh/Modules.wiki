For Bottom Navigation Bar include XML with its properties.

  

     <android.support.design.widget.BottomNavigationView
                android:id="@+id/bottom_navigation"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                app:labelVisibilityMode="labeled"
                android:layout_alignParentBottom="true"
                android:background="@android:color/white"
                app:itemIconTint="@color/bottom_navigation"
                app:itemTextColor="@color/bottom_navigation"
                app:menu="@menu/navigation_home" />

bottom_navigation.xml (this xml for )

    <?xml version="1.0" encoding="utf-8"?>
    <selector xmlns:android="http://schemas.android.com/apk/res/android">
        <item
                android:state_checked="true"
                android:color="@color/colorPrimary" />
        <item
                android:state_checked="false"
                android:color="@android:color/black" />
    </selector>

navigation_home.xml

    <?xml version="1.0" encoding="utf-8"?>
    <menu xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto">
    
        <item
                android:id="@+id/nav_speak"
                android:icon="@drawable/ic_menu_camera"
                android:title="@string/menu_speak_to"/>
        <item
                android:id="@+id/nav_search"
                android:icon="@drawable/ic_menu_gallery"
                android:title="@string/menu_search"/>
        <item
                android:id="@+id/nav_call"
                android:icon="@drawable/ic_menu_slideshow"
                android:title="@string/menu_call"/>
        <item
                android:id="@+id/nav_profile"
                android:icon="@drawable/ic_menu_manage"
                android:title="@string/menu_profile"/>
    
    </menu>

and this is things we have to do in the Activity or Fragment.

      public class MainActivity extends AppCompatActivity implements BottomNavigationView.OnNavigationItemSelectedListener {
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        getSupportActionBar().setTitle("Welcome ABC");

        BottomNavigationView mMenu = findViewById(R.id.bottom_navigation);
        mMenu.setOnNavigationItemSelectedListener(this);

        getSupportFragmentManager().beginTransaction().replace(R.id.layout, new SpeakToFragment()).commit();

    }

    @Override
    public boolean onNavigationItemSelected(@NonNull MenuItem menuItem) {
        switch (menuItem.getItemId()) {
            case R.id.nav_speak:
                break;
            case R.id.nav_search:
                break;
            case R.id.nav_call:
                break;
            default:
        }
        return false;
    }
    }

