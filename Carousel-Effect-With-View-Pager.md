Here is Layout for activity or fragment.

    <?xml version="1.0" encoding="utf-8"?>
    <android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <androidx.viewpager.widget.ViewPager
        android:id="@+id/pager"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_gravity="center" />

    <View
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="#B07986CB" />


    <androidx.viewpager.widget.ViewPager
        android:id="@+id/viewpagerTop"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_centerInParent="true"
        android:clipToPadding="false"
        android:paddingLeft="50dp"
        android:paddingRight="50dp"
        android:paddingTop="100dp"
        android:paddingBottom="100dp"
        android:layout_gravity="center"/>

       </android.support.constraint.ConstraintLayout>

Here is activity or fragment code

        ViewPager mPager, viewpagerTop;
        mPager = findViewById(R.id.pager);
        viewpagerTop = findViewById(R.id.viewpagerTop);
        viewpagerTop.setClipChildren(false);
        viewpagerTop.setPageMargin(getResources().getDimensionPixelOffset(R.dimen.pager_margin));
        viewpagerTop.setOffscreenPageLimit(3);
        viewpagerTop.setPageTransformer(false, new CarouselEffectTransformer(this)); // Set transformer
        
        MyViewAdapter pagerAdapter = new MyViewAdapter(this);
        mPager.setAdapter(pagerAdapter);
        viewpagerTop.setAdapter(pagerAdapter);
        mPager.addOnPageChangeListener(new ViewPager.OnPageChangeListener() {
            @Override
            public void onPageScrolled(int position, float positionOffset, int positionOffsetPixels) {
                int width = mPager.getWidth();
                mPager.scrollTo((int) (width * position + width * positionOffset), 0);
            }
            
            @Override
            public void onPageSelected(int position) {
            
            }
            
            @Override
            public void onPageScrollStateChanged(int state) {
            
            }
        });

Here is MyViewAdapter.class

    public class MyViewAdapter extends PagerAdapter {
    private LayoutInflater layoutInflater;

    private Context m;
    
    
    public MyViewAdapter(Context c) {
        m=c;
        layoutInflater=LayoutInflater.from(c);
    }
    
    @Override
    public Object instantiateItem(ViewGroup container, int position) {
        View view = layoutInflater.inflate(R.layout.item, container, false);
        container.addView(view,0);
        return view;
    }
    
    @Override
    public int getCount() {
        return 10;
    }
    
    @Override
    public boolean isViewFromObject(View view, Object obj) {
        
        return view==obj;
    }
    
    
    @Override
    public void destroyItem(ViewGroup container, int position, Object object) {
        View view = (View) object;
        container.removeView(view);
    }
    }

and here is CarouselEffectTransformer.class // this class for the back pager which is below the main pager.

    class CarouselEffectTransformer  implements ViewPager.PageTransformer {
    
    private int maxTranslateOffsetX;
    private ViewPager viewPager;
    
    public CarouselEffectTransformer(Context context) {
        this.maxTranslateOffsetX = dp2px(context, 180);
    }
    
    public void transformPage(View view, float position) {
        if (viewPager == null) {
            viewPager = (ViewPager) view.getParent();
        }
        
        int leftInScreen = view.getLeft() - viewPager.getScrollX();
        int centerXInViewPager = leftInScreen + view.getMeasuredWidth() / 2;
        int offsetX = centerXInViewPager - viewPager.getMeasuredWidth() / 2;
        float offsetRate = (float) offsetX * 0.38f / viewPager.getMeasuredWidth(); // change 0.38 accordingly to your requirment
        float scaleFactor = 1 - Math.abs(offsetRate);
        
        if (scaleFactor > 0) {
            view.setScaleX(scaleFactor);
            view.setScaleY(scaleFactor);
            view.setTranslationX(-maxTranslateOffsetX * offsetRate);
            //ViewCompat.setElevation(view, 0.0f);
        }
        ViewCompat.setElevation(view, scaleFactor);
        
    }
    
    /**
     * Dp to pixel conversion
     */
    private int dp2px(Context context, float dipValue) {
        float m = context.getResources().getDisplayMetrics().density;
        return (int) (dipValue * m + 0.5f);// gap between item
    }
    
    }


