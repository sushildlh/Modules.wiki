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