Use this class for using SharePrefernce

    public class MySharePrefernce {
    public static void setSharePrefernceData(Context ctx, String name, String data) {
        SharedPreferences.Editor editor = PreferenceManager.getDefaultSharedPreferences(ctx).edit();
        editor.putString(name, data);
        editor.commit();
    }

    public static String getSharePrefernceData(Context ctx, String name) {
        return PreferenceManager.getDefaultSharedPreferences(ctx).getString(name, "");
    }

    public static void setSharePrefernceBoolean(Context ctx, String name, boolean flag) {
        SharedPreferences.Editor editor = PreferenceManager.getDefaultSharedPreferences(ctx).edit();
        editor.putBoolean(name, flag);
        editor.commit();
    }

    public static boolean getSharePrefernceBoolean(Context ctx, String name) {
        return PreferenceManager.getDefaultSharedPreferences(ctx).getBoolean(name, false);
    }
    }