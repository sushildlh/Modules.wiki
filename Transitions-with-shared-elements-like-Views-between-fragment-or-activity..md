XML from Activity one.

 

    <TextView
                android:id="@+id/label_mobile"
                android:layout_width="match_parent"
                android:layout_marginTop="@dimen/margin_40"
                android:layout_height="wrap_content"
                android:transitionName="label"
                android:layout_marginRight="@dimen/margin_30"
                android:layout_marginLeft="@dimen/margin_30"
                android:text="Please enter your Mobile number to continue"
        />
    
    
        <LinearLayout
                android:layout_width="match_parent"
                android:orientation="horizontal"
                android:id="@+id/layout_mobile"
                android:transitionName="mobile"
                android:layout_marginRight="@dimen/margin_30"
                android:layout_marginLeft="@dimen/margin_30"
                android:layout_height="wrap_content">
    
    
            <TextView
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="+91"
                    android:textSize="@dimen/text_size_20"/>
    
            <EditText
                    android:id="@+id/edit_mobile"
                    android:layout_width="match_parent"
                    android:hint="9989898989"
                    android:clickable="false"
                    android:focusable="false"
                    android:layout_height="wrap_content"/>
    
        </LinearLayout>

Code from Activity one

 
    final TextView mLabel = findViewById(R.id.label_mobile);
    final LinearLayout mLayout = findViewById(R.id.layout_mobile);
    Intent intent = new Intent(context, LoginWithMobileActivity.class);
                    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
                        Pair<View, String> p1 = Pair.create((View) mLabel, "label");
                        Pair<View, String> p2 = Pair.create((View) mLayout, "mobile");
                        ActivityOptionsCompat options =  ActivityOptionsCompat.
                                makeSceneTransitionAnimation(LoginActivity.this, p1, p2);
                        startActivity(intent, options.toBundle());
                    } else {
                        startActivity(intent);
                    }

and the last XML from Activity two.

     <TextView
                android:id="@+id/label_mobile"
                android:transitionName="label"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginRight="@dimen/margin_30"
                android:layout_marginLeft="@dimen/margin_30"
                android:text="Please enter your Mobile number to continue"
                android:layout_marginTop="@dimen/margin_50"/>
    
    
        <LinearLayout
                android:layout_width="match_parent"
                android:orientation="horizontal"
                android:id="@+id/layout_mobile"
                android:transitionName="mobile"
                android:layout_marginRight="@dimen/margin_30"
                android:layout_below="@+id/label_mobile"
                android:layout_marginLeft="@dimen/margin_30"
                android:layout_height="wrap_content">
    
    
            <TextView
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="+91"
                    android:id="@+id/country"
                    android:textSize="@dimen/text_size_20"/>
    
            <EditText
                    android:layout_width="match_parent"
                    android:hint="9989898989"
                    android:layout_height="wrap_content"/>
    
        </LinearLayout>

Here are Some Examples Link:- 

[My Answer Using activity][6]

[Shared Element Activity Transition][1]

[Start an activity using an animation][2]

[Easy Android: Shared Element Transition][3]

[Android Shared-Element Transitions for all][4]

[Shared Element Transitions - Part 1: Activities][5]

[6]: https://stackoverflow.com/a/56612899/5305430
  [1]: https://guides.codepath.com/android/shared-element-activity-transition
  [2]: https://developer.android.com/training/transitions/start-activity
  [3]: https://android.jlelse.eu/easy-android-shared-element-transition-ac36952a4a4
  [4]: https://medium.com/@aitorvs/android-shared-element-transitions-for-all-b90e9361507d
  [5]: https://mikescamell.com/shared-element-transitions-part-1/