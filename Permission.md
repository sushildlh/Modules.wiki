### For Camera Caputure.

value of `Constants.MY_PERMISSIONS_REQUEST_CAMERA = 100;`

on Click for camera....

      requestCameraPermissions();

and other works..

        private void requestCameraPermissions() {
        if (!PermissionUtils.hasCameraPermission(activity) || !PermissionUtils.hasStoragePermission(activity)) {
            if (ActivityCompat.shouldShowRequestPermissionRationale(activity, Manifest.permission.CAMERA) || ActivityCompat.shouldShowRequestPermissionRationale(activity, Manifest.permission.WRITE_EXTERNAL_STORAGE)) {
                
                requestPermissions(new String[]{Manifest.permission.CAMERA, Manifest.permission.READ_EXTERNAL_STORAGE, Manifest.permission.WRITE_EXTERNAL_STORAGE}, Constants.MY_PERMISSIONS_REQUEST_CAMERA);
                
                
            } else if (PetHealthSharePrefernce.getSharePrefernceBoolean(activity, "camera") || PetHealthSharePrefernce.getSharePrefernceBoolean(activity, "storage")) {
                PermissionUtils.alertConfirm(activity, "Need Camera & Storage Permission", "This app needs Camera & Storage permission.", Constants.MY_PERMISSIONS_REQUEST_CAMERA, this);
            } else {
                //just request the permission
                requestPermissions(new String[]{Manifest.permission.CAMERA, Manifest.permission.READ_EXTERNAL_STORAGE, Manifest.permission.WRITE_EXTERNAL_STORAGE}, Constants.MY_PERMISSIONS_REQUEST_CAMERA);
            }
            
            MySharePrefernce.setSharePrefernceBoolean(activity, "camera", true);
            MySharePrefernce.setSharePrefernceBoolean(activity, "storage", true);
            
            
        } else {
            // You work if permission is already granted.
        }
        }


and Activity or fragment onRequestPermissionsResult() method.

    @Override
    public void onRequestPermissionsResult(int requestCode, String permissions[], int[] grantResults) {
        switch (requestCode) {
            
            case Constants.MY_PERMISSIONS_REQUEST_CAMERA:
                if (PermissionUtils.validateGrantedPermissions(grantResults)) {
                    // You work if permission is already granted.
                } else {
                    if (!ActivityCompat.shouldShowRequestPermissionRationale(activity, Manifest.permission.CAMERA) && !ActivityCompat.shouldShowRequestPermissionRationale(activity, Manifest.permission.WRITE_EXTERNAL_STORAGE)) {
                        Toast.makeText(activity, "Unable to get Permission", Toast.LENGTH_LONG).show();
                    }
                }
                break;
        }
        }

### For Internal and External Storage.

value of `Constants.REQUEST_STORAGE_PERMS = 101;`

on Click for access the internal or external Storage.

        private void requestGalleryPermissions() {
        if (!PermissionUtils.hasStoragePermission(activity)) {
            if (ActivityCompat.shouldShowRequestPermissionRationale(activity, Manifest.permission.WRITE_EXTERNAL_STORAGE)) {
                
                requestPermissions(new String[]{Manifest.permission.READ_EXTERNAL_STORAGE, Manifest.permission.WRITE_EXTERNAL_STORAGE}, Constants.REQUEST_STORAGE_PERMS);
                
                
            } else if (PetHealthSharePrefernce.getSharePrefernceBoolean(activity, "storage")) {
                PermissionUtils.alertConfirm(activity, "Need Storage Permission", "This app needs storage permission.", Constants.REQUEST_STORAGE_PERMS, this);
            } else {
                //just request the permission
                requestPermissions(new String[]{Manifest.permission.READ_EXTERNAL_STORAGE, Manifest.permission.WRITE_EXTERNAL_STORAGE}, Constants.REQUEST_STORAGE_PERMS);
                
            }
            
            MySharePrefernce.setSharePrefernceBoolean(activity, "storage", true);
            
        } else {
            // when permission already granted
        }
        }

and Activity or fragment onRequestPermissionsResult() method.

    @Override
    public void onRequestPermissionsResult(int requestCode, String permissions[], int[] grantResults) {
        switch (requestCode) {
            
            case Constants.REQUEST_STORAGE_PERMS:
                if (Utility.validateGrantedPermissions(grantResults)) {
                   // when permission already granted
                } else {
                    if (!ActivityCompat.shouldShowRequestPermissionRationale(activity, Manifest.permission.WRITE_EXTERNAL_STORAGE)) {
                        
                        Toast.makeText(activity, "Unable to get Permission", Toast.LENGTH_LONG).show();
                    }
                }
                
                break;
        }
        }

PermissionUtilty class is below ....

    public class PermissionUtils {
    
    public static boolean hasCameraPermission(Context context) {
        int cameraPermissionCheck = ContextCompat.checkSelfPermission(context, Manifest.permission.CAMERA);
        return !(Build.VERSION.SDK_INT >= Build.VERSION_CODES.M
                && cameraPermissionCheck == PackageManager.PERMISSION_DENIED);
    }
    
    public static void requestCameraPermissions(Activity activity, int requestCode) {
        ActivityCompat.requestPermissions(activity, new String[]{Manifest.permission.CAMERA},
                requestCode);
    }
    
    public static boolean validateGrantedPermissions(int[] grantResults) {
        boolean isGranted = true;
        if (grantResults != null && grantResults.length > 0) {
            for (int i = 0; i < grantResults.length; i++) {
                if (grantResults[i] == PackageManager.PERMISSION_DENIED) {
                    isGranted = false;
                    break;
                }
            }
            return isGranted;
        } else {
            isGranted = false;
            return isGranted;
        }
    }
    
    public static void requestStoragePermissions(Activity activity, int requestCode) {
        int hasReadPermission = ContextCompat.checkSelfPermission(activity, Manifest.permission.READ_EXTERNAL_STORAGE);
        int hasWritePermission = ContextCompat.checkSelfPermission(activity, Manifest.permission.WRITE_EXTERNAL_STORAGE);
        List<String> permissions = new ArrayList<>();
        if (hasReadPermission != PackageManager.PERMISSION_GRANTED) {
            permissions.add(Manifest.permission.READ_EXTERNAL_STORAGE);
        }
        
        if (hasWritePermission != PackageManager.PERMISSION_GRANTED) {
            permissions.add(Manifest.permission.WRITE_EXTERNAL_STORAGE);
        }
        
        if (!permissions.isEmpty()) {
            ActivityCompat.requestPermissions(activity, permissions.toArray(new String[permissions.size()]), requestCode);
        }
    }
    
    public static boolean hasStoragePermission(Context context) {
        int writePermissionCheck = ContextCompat.checkSelfPermission(context,
                Manifest.permission.WRITE_EXTERNAL_STORAGE);
        int readPermissionCheck = ContextCompat.checkSelfPermission(context,
                Manifest.permission.READ_EXTERNAL_STORAGE);
        return !(Build.VERSION.SDK_INT >= Build.VERSION_CODES.M
                && (writePermissionCheck == PackageManager.PERMISSION_DENIED
                || readPermissionCheck == PackageManager.PERMISSION_DENIED));
    }
    
    public static void alertConfirm(final Activity c, String title, String message, final int requestcode, final android.support.v4.app.Fragment f) {
        AlertDialog.Builder builder = new AlertDialog.Builder(c);
        builder.setTitle(title);
        builder.setMessage(message);
        builder.setPositiveButton("Go to Setting", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                dialog.cancel();
                Intent intent = new Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS);
                Uri uri = Uri.fromParts("package", c.getPackageName(), null);
                intent.setData(uri);
                f.startActivityForResult(intent, requestcode);
            }
        });
        builder.setNegativeButton("Dismiss", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                dialog.cancel();
            }
        });
        builder.show();
    }
    
    public static void alertConfirmForDeclinedPermission(final Activity c, String title, String message, final int requestcode, final android.support.v4.app.Fragment f) {
        AlertDialog.Builder builder = new AlertDialog.Builder(c);
        builder.setTitle(title);
        builder.setMessage(message);
        builder.setPositiveButton("Go to Setting", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                dialog.cancel();
                Intent intent = new Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS);
                Uri uri = Uri.fromParts("package", c.getPackageName(), null);
                intent.setData(uri);
                if (f != null)
                    f.startActivityForResult(intent, requestcode);
                else
                    c.startActivityForResult(intent, requestcode);
            }
        });
        builder.setNegativeButton("Dismiss", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                dialog.cancel();
            }
        });
        builder.show();
    }
    
    }
