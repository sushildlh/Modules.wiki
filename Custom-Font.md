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

Set your font on Toolbar text. Get your font from font folder which is inside your res.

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

Set font in your Layout 

Create Your Own TextView like below

    public class MyTextView extends AppCompatTextView {
    public MyTextView (Context context) {
        super(context);
        init(null);
    }

    public MyTextView (Context context, AttributeSet attrs) {
        super(context, attrs);
        init(attrs);
    }

    public MyTextView (Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        init(attrs);
    }
    private void init(AttributeSet attr){
        if(attr!=null){
            TypedArray typedArray=getContext().obtainStyledAttributes(attr, R.styleable.MyTextView);
            String fontName=typedArray.getString(R.styleable.MyTextView_fontName);
            if(fontName!=null){
                setTypeface(Typefaces.getTypeFace(getContext(),fontName));
            }
            typedArray.recycle();
        }

    }
    }

Create Typefaces class for all possible Font. All font files are inside your assets folder which is in your main folder.


    public class Typefaces {

    private static final Hashtable<String, Typeface> cache = new Hashtable<>();

    public static Typeface getTypeFace(Context context, String assetPath){

        synchronized (cache){
            if (!cache.containsKey(assetPath)){
                try {
                    Typeface typeface = Typeface.createFromAsset(context.getAssets(), assetPath);
                    cache.put(assetPath, typeface);
                }catch (Exception e){
                    Log.e("TypeFaces", "Typeface not loaded.");
                    return null;
                }
            }
        }

        return cache.get(assetPath);

    }

    }

Create attrs.xml file inside the values folder. Values folder is inside the res.

    <?xml version="1.0" encoding="utf-8"?>
    <resources>
    <attr name="fontName" format="string" />
    <declare-styleable name="MyTextView">
        <attr name="fontName" />
    </declare-styleable>
    <declare-styleable name="MyEditText">
        <attr name="fontName" />
    </declare-styleable>
    <declare-styleable name="MyRadioButton">
        <attr name="fontName"/>
    </declare-styleable>
    <declare-styleable name="MyCompleteTextView">
        <attr name="fontName"/>
    </declare-styleable>
    <declare-styleable name="MyButton">
        <attr name="fontName"/>
    </declare-styleable>
    <declare-styleable name="MyCheckBox">
        <attr name="fontName"/>
    </declare-styleable>
    </resources>

create all these values in your string.xml file....

    <string name="appfontbold">font_name_bold.ttf</string>
    <string name="appfontbolditalic">font_name_bolditalic.ttf</string>
    <string name="appfontitalic">font_name_italic.ttf</string>
    <string name="appfontlight">font_name_light.ttf</string>
    <string name="appfontlightitalic">font_name_lightitalic.ttf</string>
    <string name="appfontregular">font_name_regular.ttf</string>
    <string name="appfontsemibold">font_name_semibold.ttf</string>
    <string name="appfontsemibolditalic">font_name_semibolditalic.ttf</string>
    <string name="appfontthin">font_name_thin.ttf</string>
    <string name="appfontthinitalic">font_name_thinitalic.ttf</string>

and finally use in your xml like this .....

       <sam.com.View.MyTextView
        app:fontName="@string/appfontregular"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Sam" />

CustomTypefaceSpan .class

    class CustomTypefaceSpan extends TypefaceSpan {
    
    private final Typeface newType;
    
    public CustomTypefaceSpan(String family, Typeface type) {
        super(family);
        newType = type;
    }
    
    @Override
    public void updateDrawState(TextPaint ds) {
        applyCustomTypeFace(ds, newType);
    }
    
    @Override
    public void updateMeasureState(TextPaint paint) {
        applyCustomTypeFace(paint, newType);
    }
    
    private static void applyCustomTypeFace(Paint paint, Typeface tf) {
        int oldStyle;
        Typeface old = paint.getTypeface();
        if (old == null) {
            oldStyle = 0;
        } else {
            oldStyle = old.getStyle();
        }
        
        int fake = oldStyle & ~tf.getStyle();
        if ((fake & Typeface.BOLD) != 0) {
            paint.setFakeBoldText(true);
        }
        
        if ((fake & Typeface.ITALIC) != 0) {
            paint.setTextSkewX(-0.25f);
        }
        
        paint.setTypeface(tf);
    }
    }

Note:- Same for Button, Radio Button, and other Views.