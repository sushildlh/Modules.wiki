**All the answers here show a _dp->px_ conversion rather than _px->dp_, which is what the OP asked for.** Note that [`TypedValue.applyDimension`](http://developer.android.com/reference/android/util/TypedValue.html#applyDimension%28int,%20float,%20android.util.DisplayMetrics%29) cannot be used to convert px->dp, for that you must use the method described here: https://stackoverflow.com/a/17880012/504611 (quoted below for convenience).

> Without Context, elegant static methods:
> 
>     public static int dpToPx(int dp)
>     {
>         return (int) (dp * Resources.getSystem().getDisplayMetrics().density);
>     }
>     
>     public static int pxToDp(int px)
>     {
>         return (int) (px / Resources.getSystem().getDisplayMetrics().density);
>     }


Here is related [Link](https://stackoverflow.com/questions/8295986/how-to-calculate-dp-from-pixels-in-android-programmatically)

**DP to PX:**   

<!-- begin snippet: js hide: false console: true babel: false -->

<!-- language: lang-java -->

    public static int dpToPx(float dp, Context context) {
    	return (int) TypedValue.applyDimension(TypedValue.COMPLEX_UNIT_DIP, dp, context.getResources().getDisplayMetrics());
    }

<!-- end snippet -->

**SP to PX:**

    

<!-- begin snippet: js hide: false console: true babel: false -->

<!-- language: lang-java -->

    public static int spToPx(float sp, Context context) {
    	return (int) TypedValue.applyDimension(TypedValue.COMPLEX_UNIT_SP, sp, context.getResources().getDisplayMetrics());
    }

<!-- end snippet -->

**DP to SP:**

    

<!-- begin snippet: js hide: false console: true babel: false -->

<!-- language: lang-java -->

    public static int dpToSp(float dp, Context context) {
    	return (int) (dpToPx(dp, context) / context.getResources().getDisplayMetrics().scaledDensity);
    }

<!-- end snippet -->

Here is [link](https://stackoverflow.com/questions/29664993/how-to-convert-dp-px-sp-among-each-other-especially-dp-and-sp)of above Example.